[![GitHub aci issues](https://img.shields.io/github/issues/ansible/ansible/aci.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:aci)
[![GitHub aci PRs](https://img.shields.io/github/issues-pr/ansible/ansible/aci.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:aci)
[![ACI pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/440.svg?label=pinboard+update)](https://github.com/ansible/community/issues/440)

# Ansible modules for managing Cisco ACI fabrics

## News
- End-user documentation in the [Cisco ACI User Guide](https://docs.ansible.com/ansible/devel/scenario_guides/guide_aci.html)
- Develop your own ACI modules using the [Cisco ACI Development Guide](https://docs.ansible.com/ansible/devel/dev_guide/developing_modules_general_aci.html)
- New ideas and brainstorming goes in the [community plan](https://github.com/ansible/community/wiki/Network%3A-ACI-Community-plan)

**Note:** Functionality missing from the existing modules can be implemented using the idempotent **[aci_rest](http://docs.ansible.com/ansible/devel/modules/aci_rest_module.html)** module. And if you feel up to it, we made it quite easy to [create and contribute your own dedicated ACI modules](https://docs.ansible.com/ansible/devel/dev_guide/developing_modules_general_aci.html). Challenge accepted ?

## Community
| Name               | GitHub (/ IRC)                                    | Role     | Affiliation   |
|:-------------------|:--------------------------------------------------|:---------|:--------------|
| Jacob McGill       | [jmcgill298](https://github.com/jmcgill298)       | Reviewer | NetworkToCode |
| Ramses Smeyers     | [rsmeyers](https://github.com/rsmeyers)           | Reviewer | Cisco         |
| Simon Metzger      | [smnmtzgr](https://github.com/smnmtzgr)           | Reviewer | dmTECH GmbH   |
| Mike Torelli       | [mtorelli](https://github.com/mtorelli)           | Reviewer | NetApp        |
| Devarshi Shah      | [devarshishah3](https://github.com/devarshishah3) | Reviewer | Cisco         |
| Derrick Johnson    | [derricktj](https://github.com/derricktj)         | Reviewer |               |
| Thomas Renzy       | [trenzy](https://github.com/trenzy)               | Reviewer | Cisco         |
| Apoorva Gururaja   | [aciguru](https://github.com/aciguru)             | Reviewer | Cisco         |
| Bruno Calogero     | [brunocalogero](https://github.com/brunocalogero) | Member   |               |
| Swetha Chunduri    | [schunduri](https://github.com/schunduri)         | Member   | Cisco         |
| Kamlesh Koladiya   | [koladiya](https://github.com/koladiya)           | Member   | Automation    |
| Fabrizio Dall'ara  | [fadallar](https://github.com/fadallar)           | Member   | Cisco         |
| Matt Pearson       | [warriorsoul15](https://github.com/warriorsoul15) | Member   |               |
| Shreyas Srish      | [shrsr](https://github.com/shrsr)                 | Member   | Cisco         |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

# Developing ACI Modules in Ansible for beginners:
 
## Creating an ACI module:
1. Go to: https://github.com/CiscoDevNet/ansible-aci
2. Fork CiscoDevnet’s ansible-aci repo
   How to fork a repo: https://docs.github.com/en/github/getting-started-with-github/fork-a-repo
3. Clone the forked repo by going to terminal and enter: 
```
git clone https://github.com/CiscoDevNet/ansible-aci.git
```
4. Create a branch from your master by using the following commands on the terminal:
```
git master
git checkout -b <branch-name> 
```
5. Go to ansible-aci -> plugins -> modules
6. To create a module, please refer ACI Module Structure Section in https://docs.ansible.com/ansible/devel/dev_guide/developing_modules_general_aci.html
7. Name the module: aci_<aci-module-name>.py
8. Once the module has been created, it’s time for testing 

Creating a test file for the ACI module:
1. Go to ansible-aci -> tests -> intergartion -> targets
2. Create a folder having the same name as the module of the format: aci_<aci-module-name>
3. Create a folder: tasks, inside aci_<aci-module-name>
4. Create a yml file: main.yml
5. The main.yml will serve as the test file for the new module. It should have all the tasks that comprises all functions in the new module. Example is provided below for reference.
   
Example- The following test file verifies the Layer2 Out configuration on ACI module. 

```
# Test code for the ACI modules
# Copyright: (c) <year>, <Name> (@<github id>)

# GNU General Public License v3.0+ (see LICENSE or https://www.gnu.org/licenses/gpl-3.0.txt)

- name: Test that we have an ACI APIC host, ACI username and ACI password
  fail:
    msg: 'Please define the following variables: aci_hostname, aci_username and aci_password.'
  when: aci_hostname is not defined or aci_username is not defined or aci_password is not defined

- name: Set vars
   set_fact: 
   aci_info: &aci_info
    host: "{{ aci_hostname }}"
    username: "{{ aci_username }}"
    password: "{{ aci_password }}"
    validate_certs: '{{ aci_validate_certs | default(false) }}'
    use_ssl: '{{ aci_use_ssl | default(true) }}'
    use_proxy: '{{ aci_use_proxy | default(true) }}'
    output_level: debug

# CLEAN ENVIRONMENT
- name: Remove ansible_tenant if it already exists
  aci_tenant:
    <<: *aci_info 
    tenant: ansible_tenant
    state: absent

- name: Add a new tenant required for l2out
   aci_tenant:
    <<: *aci_info 
    tenant: ansible_tenant
    description: Ansible tenant
    state: present

# ADD l2out 
- name: Add L2Out
  aci_l2out:
    <<: *aci_info
    tenant: ansible_tenant
    l2out: ansible_l2out
    description: Test deployment 
    bd: ansible_bd
    domain: l2Dom
    vlan: 3200
    state: present
  register: add_l2out

- name: Verify that ansible_l2out has been created with correct attributes
  assert:
    that:
    - add_l2out.current.0.l2extOut.attributes.dn == "uni/tn-ansible_tenant/l2out-ansible_l2out"
    - add_l2out.current.0.l2extOut.attributes.name == "ansible_l2out"

# ADD l2out again to check idempotency
- name: Add the L2Out again
  aci_l2out:
    <<: *aci_info
    tenant: ansible_tenant
    l2out: ansible_l2out
    description: Test deployment 
    bd: ansible_bd
    domain: l2Dom
    vlan: 3200
    state: present
  register: add_l2out_again

- name: Verify that ansible_l2out stays the same
  assert:
    that:
    - add_l2out_again is not changed

# QUERY l2out
- name: Query the L2Out  
  aci_l2out:
    <<: *aci_info
    tenant: ansible_tenant
    l2out: ansible_l2out
    state: query
  register: query_l2out

- name: Verify the attributes under query_l2out
  assert:
    that:
    - query_l2out is not changed
    - query_l2out.current.0.l2extOut.attributes.dn == "uni/tn-ansible_tenant/l2out-ansible_l2out"
    - query_l2out.current.0.l2extOut.attributes.name == "ansible_l2out"

- name: Query all l2outs under a specific tenant
  aci_l2out:
    <<: *aci_info
    tenant: ansible_tenant
    state: query
  register: query_l2out_all

- name: Verify query_l2out_all
  assert:
    that:
    - query_l2out_all is not changed

# DELETE l2out
- name: Remove the L2Out 
  aci_l2out:
    <<: *aci_info
    tenant: ansible_tenant
    l2out: ansible_l2out
    state: absent
  register: remove_l2out

- name: Verify remove_l2out
  assert:
    that:
    - remove_l2out is changed
    - remove_l2out.previous.0.l2extOut.attributes.dn == "uni/tn-ansible_tenant/l2out-ansible_l2out"
    - remove_l2out.previous.0.l2extOut.attributes.name == "ansible_l2out"
```

Run the test:
1. Go to ansible-aci -> tests -> intergartion -> inventory.networking and update the file. 
       Example-
      	 [aci]
	 <apic-label-name> ansible_host=<apic-host> ansible_connection=local aci_hostname=<apic-host> aci_username=<apic-			 username>aci_password= <apic-password>

2. Go to: ansible-aci on terminal and test the new module using the following commands:
	ansible-galaxy collection build --force
	ansible-galaxy collection install cisco-aci-* --force
	cd ~/.ansible/collections/ansible_collections/cisco/aci
	ansible-test sanity --docker --color --truncate 0 -v --coverage
	ansible-test network-integration --docker --color --truncate 0 -vvv --coverage aci_<your module name>
	ansible-test coverage report
	ansible-test coverage html
	open ~/.ansible/collections/ansible_collections/cisco/aci/tests/output/reports/coverage/index.html


Commit and Push the code to your forked repo:
	The following git commands are for your reference-
	1. git status
	2. git add <new-files>
	3. git commit -m <commit message>
	4. git fetch upstream master
	5. git rebase upstream/master
	6. git push origin <branch-name>

Make a pull request from your forked repo to the original repo.

## Existing Modules

### ACI 
* aci_aaa_user_certificate
* aci_aaa_user
* aci_access_port_block_to_access_port
* aci_access_port_to_interface_policy_leaf_profile
* aci_access_sub_port_block_to_access_port
* aci_aep_to_domain
* aci_aep
* aci_ap
* aci_bd_dhcp_label
* aci_bd_subnet
* aci_bd_to_l3out
* aci_bd
* aci_cloud_cidr
* aci_cloud_ctx_profile
* aci_cloud_provider
* aci_cloud_region
* aci_cloud_subnet
* aci_cloud_vpn_gateway
* aci_cloud_zone
* aci_config_rollback
* aci_config_snapshot
* aci_contract_subject_to_filter
* aci_contract_subject_to_service_graph
* aci_contract_subject
* aci_contract
* aci_domain_to_encap_pool
* aci_domain_to_vlan_pool
* aci_domain
* aci_encap_pool_range
* aci_encap_pool
* aci_epg_monitoring_policy
* aci_epg_to_contract_master
* aci_epg_to_contract
* aci_epg_to_domain
* aci_epg
* aci_fabric_node
* aci_fabric_scheduler
* aci_filter_entry
* aci_filter
* aci_firmware_group_node
* aci_firmware_group
* aci_firmware_policy
* aci_firmware_source
* aci_interface_policy_cdp
* aci_interface_policy_fc
* aci_interface_policy_l2
* aci_interface_policy_leaf_breakout_port_group
* aci_interface_policy_leaf_policy_group
* aci_interface_policy_leaf_profile
* aci_interface_policy_link_level
* aci_interface_policy_lldp
* aci_interface_policy_mcp
* aci_interface_policy_ospf
* aci_interface_policy_port_channel
* aci_interface_policy_port_security
* aci_interface_selector_to_switch_policy_leaf_profile
* aci_l2out_extepg
* aci_l2out
* aci_l3out_extepg_to_contract
* aci_l3out_extepg
* aci_l3out_extsubnet
* aci_l3out_logical_interface_vpc_member
* aci_l3out_logical_node_profile
* aci_l3out_route_tag_policy
* aci_l3out_static_routes
* aci_l3out
* aci_maintenance_group_node
* aci_maintenance_group
* aci_maintenance_policy
* aci_node_mgmt_epg
* aci_rest
* aci_static_binding_to_epg
* aci_static_node_mgmt_address
* aci_switch_leaf_selector
* aci_switch_policy_leaf_profile
* aci_switch_policy_vpc_protection_group
* aci_system
* aci_taboo_contract
* aci_tenant_action_rule_profile
* aci_tenant_ep_retention_policy
* aci_tenant_span_dst_group
* aci_tenant_span_src_group_to_dst_group
* aci_tenant_span_src_group
* aci_tenant
* aci_vlan_pool_encap_block
* aci_vlan_pool
* aci_vmm_credential
* aci_vrf

### MSO
* mso_backup
* mso_dhcp_option_policy_option
* mso_dhcp_option_policy
* mso_dhcp_relay_policy_provider
* mso_dhcp_relay_policy
* mso_label
* mso_rest
* mso_role
* mso_schema_site_anp_epg_domain
* mso_schema_site_anp_epg_selector
* mso_schema_site_anp_epg_staticleaf
* mso_schema_site_anp_epg_staticport
* mso_schema_site_anp_epg_subnet
* mso_schema_site_anp_epg
* mso_schema_site_anp
* mso_schema_site_bd_l3out
* mso_schema_site_bd_subnet
* mso_schema_site_bd
* mso_schema_site_external_epg_selector
* mso_schema_site_vrf_region_cidr_subnet
* mso_schema_site_vrf_region_cidr
* mso_schema_site_vrf_region_hub_network
* mso_schema_site_vrf_region
* mso_schema_site_vrf
* mso_schema_site
* mso_schema_template_anp_epg_contract
* mso_schema_template_anp_epg_selector
* mso_schema_template_anp_epg_subnet
* mso_schema_template_anp_epg
* mso_schema_template_anp
* mso_schema_template_bd_subnet
* mso_schema_template_bd
* mso_schema_template_contract_filter
* mso_schema_template_deploy_status
* mso_schema_template_deploy
* mso_schema_template_external_epg_contract
* mso_schema_template_external_epg_selector
* mso_schema_template_external_epg_subnet
* mso_schema_template_external_epg
* mso_schema_template_externalepg
* mso_schema_template_filter_entry
* mso_schema_template_l3out
* mso_schema_template_migrate
* mso_schema_template_vrf_contract
* mso_schema_template_vrf
* mso_schema_template
* mso_schema
* mso_site
* mso_tenant_site
* mso_tenant
* mso_user
* mso_version 

## Action plan

### Ideas
- Cloud APIC support
- An aci_rest action plugin for templating ACI payload -- @rost-d
- Document aci_rest payload limit
- Persistent connection plugin for ACI and MSO
  [#36100](https://github.com/ansible/ansible/pull/36100)
  - Hostname could be a list of APICs so playbooks still work if one is down or in maintenance
    [proposals#97](https://github.com/ansible/proposals/issues/97)
  - Centralize connection information (credentials, proxy, settings) ?
  - Handle HTTP errors more gracefully
  - Write platform_aci documentation
- **Provide an implementation for "squashing" (aggregating data)**
  [proposals#71](https://github.com/ansible/proposals/issues/71)
  - This would speed up runs with thousands of items using a single module task
  - It would make use of the existing looping syntax, and requires core support
- **Provide an implementation for "pure" state**
  [proposals#71](https://github.com/ansible/proposals/issues/71)
  - This would make it possible to define all existing entries, rather than adding/removing items
  - Required for real declarative use of Ansible
- **Run ACI integration tests through [Distributed CI](https://github.com/ansible/dci-partner-ansible)** -- @devarshishah3 @nilloBE
  - Testing multiple Ansible version and ACI versions
  - This is required if we want the modules to be tested automatically on every change
  - This is mandatory to guarantee quality (fit-for-purpose)
- Look into ACI notification handlers
  - **aci_wait_for** -- A generic module for waiting for some event to happen (e.g. fully-fit)
- Update aci-model role using ACI modules
- Upstream aci_listify as a generic Jinja plugin
- **Discuss on how we want to provide facts to users**
  - Make a list of all operational tasks and what facts are required
  - Integrate standard facts into ACI `gather_facts`
  - Add specialized facts module(s) (related to ACI, APIC, etc.)
    - Can we structure facts so it matches ACI object model ?
    - Can we feed this back into ACI as well ?
    - **Feedback welcome from operational teams !!**
- [New ACI modules](https://github.com/ansible/ansible/pulls?q=is:open+is:pr+label:aci+label:new_module):
  - aci_bd_dhcp_label/aci_bd_dhcp_association -- @sig9org
    [#32571](https://github.com/ansible/ansible/pull/32571)
- New ACI Multi-Site modules
  - mso_role_permission
  - mso_schema_service_graph (@devarshishah3)
  - mso_schema_preferred_group (@devarshishah3)
  - mso_self_signed_cert (@devarshishah3)
  - mso_log_streaming (@devarshishah3)
  - mso_aaa_ldap (@devarshishah3)
  - mso_schema_site_anp_epg_selector
  - mso_schema_site_anp_epg_selector_expression
  - mso_schema_site_anp_epg_usegattr ??
  - mso_schema_site_externalepg
  - mso_schema_site_externalepg_subnet
  - mso_schema_site_intersitel3out
  - mso_schema_template_anp_epg_selector
  - mso_schema_template_anp_epg_selector_expression
  - mso_schema_template_anp_epg_usegattr ??
  - mso_schema_template_contract_filter_directive
  - mso_schema_template_externalepg_subnet
  - mso_schema_template_vrf_contract (incl. consumer and provider)
  - mso_tenant_site
  - mso_tenant_user
  - mso_user_role

## Caveats
### ACI Multi-Site
- PATCH API has some deficiencies requiring edits/deletes to be referenced by index, this can cause corruption on concurrent access
- Undeploy schema template reports "Successfully deployed"
- Filter entry names with spaces cause APIC issues
- Creating schema's without a template is not possible,
  so we cannot create a msc_schema and msc_schema_template module
- Lookup plugins would be nice, but connection parameters are a problem
- There is an issue when using the same template name on different schemas/tenants
