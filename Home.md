Welcome to the upbound-provider-aws wiki!


KMS Key id referenced as id in:

config.go:
* volume.ebs
* alias.kms
* ciphertext.kms
* cluster_instance.rds
* replicationGroup.elasticache
* cluster.ecs (execute_command_configturation)
* instance.ec2 (root_block_device and ebs_block_device)

route53 uses a custom extractor?

generated kms_key_id
* eventdatastore.cloudtrail *called id in docs*
* trail.cloudtrail
* group.cloudwatchlogs
* cluster.docdb
* amicopy.ec2
* ebssnapshotcopy.ec2
* ebssnapshotimport.ec2
* lustrefilesystem.fsx
* ontapfilesystem.fsx
* component.imagebuilder
* containerrecipe.imagebuilder
* stream.kinesis            *called id in docs*
* stream.kinesisvideo       *called id in docs*
* geofencecollection.location *a key identifier*
* tracker.location
* cluster.rds
* clusteractivitystream.rds
* dbautomatedbackupsreplication.rds
* dbsnapshotcopy.rds        *called id in docs*
* cluster.redshift
* snapshotcopygrant.redshift
* redshiftserverlessnamespace.redshiftserverless
* bucketobject.s3
* object.s3
* domain.sagemaker
* notebookinstance.sagemaker
* secret.secretsmanager     *arn or id*
* database.timestreamwrite