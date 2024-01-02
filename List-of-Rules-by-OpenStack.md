
Up to date on 01-Nov-2023

| Name                                                                   | Description                                                                         |
|------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| ecc-openstack-001-instance_has_default_sg_attached                     | Instances have default security group attached                                      |
| ecc-openstack-002-volume_not_in_use                                    | Unused volumes exist                                                                |
| ecc-openstack-003-user_has_admin_privileges_on_domain_and_system_level | Users have administrator privileges on domain or system level                       |
| ecc-openstack-004-user_disabled                                        | Disabled users exist                                                                |
| ecc-openstack-005-volume_not_encrypted                                 | Volumes with disabled encryption                                                    |
| ecc-openstack-006-instance_volume_delete_on_termination_enabled        | Volumes attached to instances are not marked for deletion upon instance termination |
| ecc-openstack-007-instance_is_public                                   | Instances have public IP address                                                    |
| ecc-openstack-008-volume_in_state_error                                | Volumes have an 'error' status                                                      |
| ecc-openstack-009-project_without_tags                                 | Project without tag information                                                     |
| ecc-openstack-010-instance_without_tags_or_meta                        | Instance without tags or metadata information                                       |
| ecc-openstack-011-volume_without_metadata                              | Volumes without metadata information                                                |
| ecc-openstack-012-prevent_unrestricted_ingress                         | Security groups with unrestricted incoming traffic                                  |
| ecc-openstack-013-security_group_ingress_unrestricted_22               | Security groups with unrestricted incoming traffic to SSH (22) port                 |
| ecc-openstack-014-security_group_ingress_unrestricted_80_and_443       | Security groups with unrestricted incoming traffic to ports 80 or 443               |
| ecc-openstack-015-default_security_group_not_restricts_all_traffic     | Default security groups do not restrict all traffic                                 | 
| ecc-openstack-016-security_group_ingress_unrestricted_3389             | Security groups with unrestricted incoming traffic to RDP (3389) port               |
| ecc-openstack-017-security_group_ingress_unrestricted_27017            | Security groups with unrestricted incoming traffic to MongoDB (27017) port          |
| ecc-openstack-018-security_group_ingress_unrestricted_3306             | Security groups with unrestricted incoming traffic to MySQL (3306) port             |
| ecc-openstack-019-security_group_ingress_unrestricted_1521             | Security groups with unrestricted incoming traffic to Oracle database (1521) port   |
| ecc-openstack-020-security_group_ingress_unrestricted_1433_1434        | Security groups with unrestricted incoming traffic to MSSQL ports 1433, 1434        |
| ecc-openstack-021-security_group_ingress_unrestricted_5432             | Security groups with unrestricted incoming traffic to PostgreSQL database (5432) port|
| ecc-openstack-022-security_group_ingress_unrestricted_23               | Security groups with unrestricted incoming traffic to Telnet (23) port                 |
| ecc-openstack-023-unrestricted_outbound_traffic                        | Security groups with unrestricted outbound traffic                       |
| ecc-openstack-024-security_group_without_tag_information               | Security groups without tag information                                  |
| ecc-openstack-025-server_with_unrestricted_common_ports_part1          | Security groups allow unrestricted access to ports with high risk (20-23, 25, 80, 110, 135, 143, 443, 445, 1433, 1434) |
| ecc-openstack-026-server_with_unrestricted_common_ports_part2          | Security groups allow unrestricted access to ports with high risk (3000, 3306, 3389, 4333, 5000, 5432, 5500, 5601, 8080, 8088, 8888, 9200, 9300) |
| ecc-openstack-027-user_mfa_disabled                                    | Multi-factor authentication (MFA) is not enabled for users |
| ecc-openstack-028-ignore_lockout_failure_attempts_enabled              | Users with the ignore_lockout_failure_attempts option enabled|
| ecc-openstack-029-ignore_password_expiry                               | Users with the ignore_password_expiry option enabled|
| ecc-openstack-030-user_without_password_expiration                     | Users without a password expiration date set|
| ecc-openstack-031-secret_without_expiration                            | Barbican secrets without expiration date |
| ecc-openstack-032-image_not_signed                                     | Images are not signed |
