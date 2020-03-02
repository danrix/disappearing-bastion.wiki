The following parameters are used in the CloudFormation template file and by some Lambda functions. Thus, they must be created in AWS Systems Manager > Parameter Store Prior to running the service. Some of these parameters must have a specific value (indicated after the colon) and some can have a value unique to your environment (a brief description of what can go in them is found between brackets []), but they all must share a common root path. This root path can be anything but **all** parameters must stem from this path so they can easily be referenced elsewhere in the project.

* bot/name :   [The name of the Lex bot]
* bot/alias :   [The Lex bot alias that is resolving NLP]
* lambdas/bastion_Email_Received/detail_type :   _email:received_
* lambdas/bastion_Sender_Verify/detail_type :   _sender:verified_
* lambdas/bastion_Stack_Delete/detail_type :   _stack:deleted_
* lambdas/bastion_Stack_Create/detail_type :   _verify:stack_
* lambdas/bastion_Stack_Create/detail_type/failure :   _stack:create:failed_
* lambdas/bastion_Stack_verify/detail_type/none :   _stack:none_
* lambdas/bastion_Stack_verify/detail_type/changing :   _stack:changing_
* lambdas/bastion_Stack_verify/detail_type/ready :   _stack:ready_
* bus_name :   _Bastion_
* stack/name :   _bastion_
* admins :   [comma separated list of email addresses for the group of admins]
* inner_bastion/instanceId :   [ Instance Id of the _existing_ "inner bastion" ]
* rules/names :  _bastion_revoke_reminder_loop,bastion_stack_wait_
* bucket/name :   [name of S# bucket where yaml file is stored]
* bucket/key :   _bastion_template_base.yaml_
* database/table :   [name of DynamoDb table that will hold logs of bastion activity]
* cloudformation/parameters/amiId :   [ID of the ami that CloudFormation uses to build the EC2 instance]
* lapse/pause/mins :   [number of minutes to wait before verifying that the stack was created succesfully]
* lapse/loop/mins :   [frequency, in minutes, of cyclic email notifications reminding users to delete stack after use]
* rules/verify/name :   _bastion_stack_wait_
* rules/verify/target/arn :  [full arn of "bastion_Stack_verify" lambda]
* rules/verify/target/id :   [Id of the EventBridge verify rule's verify target]
* rules/reminder/name :   _bastion_revoke_reminder_loop_
* rules/reminder/target/arn :   [full arn of "bastion_Email_Send" lambda]
* rules/reminder/target/id :   [Id of the EventBridge reminder rule's verify target]