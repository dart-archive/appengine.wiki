Migration from deprecated Managed VMs to Flexible Environment
---------------------------

Users of Google App Engine Managed VMs received a deprecation notification linking to an [upgrade guide](https://cloud.google.com/appengine/docs/flexible/python/upgrading). The legacy Managed VMs functionality will very soon no longer be available. It is therefore necessary to migrate to the new flexible environment deployment (short "flex").

The breaking changes can be grouped into two parts:

* Request-specific information, such as the currently logged-in user, are no longer available.
* AppEngine-specific API endpoints will no longer be available in the "flex" model. However most of the services these APIs provided access to have a similar standard/public Google Cloud API which can be used instead.

This page describes what will be necessary for users of Dart's `package:appengine` to transition to the new "flex" model. The version of `package:appengine` this guide is is based upon (at the time of this writing) is `0.4.0-flex.alpha.0+3`.

## Breaking changes: Removed services

With the switch to flexible environment the following services will no longer be supported and the corresponding APIs have been removed.


* `RemoteApi`: This service has been deprecated for quite some time and was removed.

* `UsersService`: Requests to a flex instance carry no longer any logged-in user information. This service has therefore been removed. Please consult the following guide for [authenticating users](https://cloud.google.com/appengine/docs/flexible/python/authenticating-users) for alternatives.

* `ModulesService`: The module APIs used until now are no longer available with the flex environment. The [AppEngine Admin API](https://cloud.google.com/appengine/docs/admin-api/) contains, amongst other things, similar functionality (e.g. support for listing services/modules, listing instances, ...). Dart users can use the auto-generated client libraries inside [package:googleapis](https://pub.dartlang.org/packages/googleapis) to access this API (see e.g. the [AppsServicesResourceApi](https://www.dartdocs.org/documentation/googleapis/0.36.0/googleapis.appengine.v1/AppsServicesResourceApi-class.html)).

## Breaking changes: Running locally

### Running apps locally
The [gcloud sdk](https://cloud.google.com/sdk/) contains no longer support for running AppEngine apps via `gcloud app run`. However it is still possible to run apps locally, even with an emulated datastore service.

#### Step 1) Starting a datastore service emulator

The gcloud sdk brings support for a datastore emulator which can be launched as follows:
```
% gcloud beta emulators datastore start
...
[datastore] If you are using a library that supports the DATASTORE_EMULATOR_HOST 
[datastore] environment variable, run:
[datastore] 
[datastore]   export DATASTORE_EMULATOR_HOST=localhost:8268
[datastore] 
[datastore] Dev App Server is now running.
...
```
#### Step 2) Start the application

The application can be started in two different ways: directly or in a similar environment to the deployed app, meaning inside a docker container.

For both cases it is necessary to obtain a service account key file (in json form) from the [Developers Console](https://console.developers.google.com) under "API Manager > Credentials > Create credentials".

##### Alternative a) Running directly with local datastore
For running the application directly a few environment variables need to be set and then the server can be launched via dart:
```
% export DATASTORE_EMULATOR_HOST=localhost:8268
% export GCLOUD_KEY=<path-to-service-account-key.json>
% export GCLOUD_PROJECT=<project-name>
% dart bin/server.dart
```

##### Alternative b) Running via Docker container with production datastore
For running the application within a docker container, which is a similar to the production environment, the `Dockerfile` needs to be changed to add the service account key and set environment variables.

```
# These lines need to be added to the Dockerfile:
ADD <path-to-service-account-key.json> /project/key.json
ENV GCLOUD_KEY /project/key.json
ENV GCLOUD_PROJECT <project-name>
```

It might also be possible to use the local emulation of datastore via docker port mappings. Though the example given above will use the production datastore.

## Breaking changes: Memcache support

The old environment had a shared memcache available to all instances of an applications. The flex instances will by-default not have any memcache support. The `package:appengine` will try to use a memcached instance running on localhost and listening to the default memcached port. If it cannot detect a memcached service on the default port, it will **fall back to a non-caching implementation**.

For now it is possible to install a memcached inside the docker container, so each flex instance will **have it's own memcached** (Please note that changing memcached entries on one flex instance will not have an affect to the other flex instances).

This can be achieved by a simple modification to the `Dockerfile` as follows:
```
FROM google/dart-runtime-base:1.22.0

# We install memcached and remove the apt-index again to keep the
# docker image diff small.
RUN apt-get update && \
    apt-get install -y memcached && \
    rm -rf /var/lib/apt/lists/*

...

# Clear out any arguments the base images might have set and ensure we start
# memcached and wait for it to come up before running the Dart app.
CMD []
ENTRYPOINT service memcached start && sleep 1 && /bin/bash /dart_runtime/dart_run.sh
```

## Breaking changes: Static file serving

Deploying flex instances will no longer allow having static handlers inside the `app.yaml` file (which were under the `handlers` section). Your application will need to take care of serving static resources. Please see the [static-serving-files](https://cloud.google.com/appengine/docs/flexible/python/serving-static-files) guide for tips on how to do this best (e.g. by using google cloud storage which can act as content delivery network).

## Breaking changes: Changes to app.yaml

As mentioned in the previous section, the `app.yaml` file does not respect the `handlers` section when using flex with Dart. The `handlers` section can therefore be removed.

The Managed VM setting `vm: true` needs to be changed to `env: flex`.

Here is an example to a simple `app.yaml` file ready to use:
```yaml
runtime: custom
env: flex

resources:
  cpu: 4

automatic_scaling:
  min_num_instances: 2
  max_num_instances: 4

skip_files:
- ^\.git/.*$
```




