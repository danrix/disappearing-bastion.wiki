These parameters must be created in AWS Systems Manager> Parameter Store. They all must share a common root path. this root path can be anything but all parameters must stem from this path so they can easily be referenced elsewhere in the project (specifically, in the CloudFormation yaml file and some Lambda functions).

* bot/name : The name of the Lex bot
* bot/alias : The Lex bot alias that is resolving NLP
* lambdas/bastion_Email_Received/detail_type : email:received
* lambdas/bastion_Sender_Verify/detail_type : sender:verified
* lambdas/bastion_Stack_Delete/detail_type : stack:deleted
* lambdas/bastion_Stack_Create/detail_type : verify:stack
* lambdas/bastion_Stack_Create/detail_type/failure : stack:create:failed
* lambdas/bastion_Stack_verify/detail_type/none : stack:none
* lambdas/bastion_Stack_verify/detail_type/changing : stack:changing
* lambdas/bastion_Stack_verify/detail_type/ready : stack:ready
* bus_name : Bastion
* stack/name : bastion
* admins : [comma separated list of email addresses for the group of admins]
* inner_bastion/instanceId : [ InstanceId of the _existing_ "inner bastion" ]
rules/names > [list] > bastion_revoke_reminder_loop,bastion_stack_wait '

bucket/name > com.gmssr.systems.bastion.cloudformation '
bucket/key > bastion_template_base.yaml '

database/table > bastionLogs '

cloudformation/parameters/amiId '

lapse/pause/mins > 10 '
lapse/loop/mins > 60 '
rules/verify/name > bastion_stack_wait '
rules/verify/target/arn > arn:aws:lambda:us-west-2:447577704312:function:bastion_Stack_verify '
rules/verify/target/id > Idfa28fe88-dd74-4179-a5a8-5fcddebe4236 '
rules/reminder/name > bastion_revoke_reminder_loop '
rules/reminder/target/arn > arn:aws:lambda:us-west-2:447577704312:function:bastion_Email_Send '
rules/reminder/target/id > Id5adb5531-6423-40c9-9681-649e563b2809 '