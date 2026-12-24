# The environment on its own, to work on it. tilt up installs the operators, then the systems, and
# reloads what each saved file changes.
load('ext://helm_resource', 'helm_resource')
load('ext://namespace', 'namespace_create')

CLUSTER = 'test-environment'
NAMESPACE = 'environment'   # where the systems go
if k8s_context() != 'kind-' + CLUSTER:
    fail('Tilt deploys only to kind-%s, which ctlptl apply -f cluster.yaml makes' % CLUSTER)

# The operators, whose kinds the systems use
helm_resource('platform', 'charts/platform', namespace='platform', flags=['--create-namespace'],
              update_dependencies=True)

# The systems. A change to the schema's or the simulator's files makes a new image, which Tilt puts in
# place of the published one, so the schema Job runs again and the simulator restarts.
namespace_create(NAMESPACE)
docker_build('ghcr.io/tycoworks/test-environment/schema', 'schema',
             only=['load.sh', 'postgres.sql', 'materialize.sql', 'views.sql'])
docker_build('ghcr.io/tycoworks/test-environment/simulator', 'simulator', only=['data.sh'])
k8s_yaml(helm('charts/environment', name='environment', namespace=NAMESPACE))
k8s_kind('Cluster', api_version='postgresql.cnpg.io/v1', pod_readiness='wait')
# Restate's pods are in a namespace of their own, where Tilt doesn't follow them
k8s_kind('RestateCluster', api_version='restate.dev/v1', pod_readiness='ignore')
# Each system on localhost, for apps' pages and tests
k8s_resource('postgres', resource_deps=['platform'], port_forwards=5432)
k8s_resource('materialize', port_forwards=6875)
k8s_resource('restate', resource_deps=['platform'])
# Tilt can't forward to pods it doesn't follow, so kubectl does, again each time Restate restarts
local_resource(
    'restate-ports',
    serve_cmd='while true; do kubectl --context kind-%s -n restate port-forward svc/restate 8080 9070; sleep 1; done' % CLUSTER,
    resource_deps=['restate'],
)
k8s_resource('schema', resource_deps=['postgres', 'materialize'])
k8s_resource('simulator', resource_deps=['schema'])
