The Executor module is responsible for executing the Verification and Validation tests requested by the [Curator](https://github.com/sonata-nfv/tng-vnv-curator) component.

It receives a test request with the associated descriptor file ([Test Descriptor](https://github.com/sonata-nfv/tng-schema/wiki/Draft-test_descriptor)), a file that contains the test configurations, dependencies, validation and verification conditions, etc.
With this information, this module generates a docker-compose file and executes the test sequence with the docker-compose tool.

The next picture shows an example of the translation between the test descriptor and the docker-compose.yaml file:

![Td2DockerCompose](images/TestDescriptor2DockerCompose.png)

Once the test is finished, the Executor check the Validation and Verification conditions, stores the results in the VnV repository and generates a "Completion Test Response" to the Curator component.