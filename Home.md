[![GitHub aci issues](https://img.shields.io/github/issues/ansible/ansible/aci.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:aci)
[![GitHub aci PRs](https://img.shields.io/github/issues-pr/ansible/ansible/aci.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:aci)
[![ACI pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/440.svg?label=pinboard+update)](https://github.com/ansible/community/issues/440)

# Ansible modules for managing Cisco ACI fabrics

## News
- **A total of [95 ACI and ACI Multi-Site modules](https://docs.ansible.com/ansible/2.8/modules/list_of_network_modules.html#aci) ship with Ansible v2.8 !**
- We have [an ACI pinboard](https://github.com/ansible/community/issues/440), subscribe to it to stay informed!
- End-user documentation in the [Cisco ACI User Guide](https://docs.ansible.com/ansible/devel/scenario_guides/guide_aci.html)
- Develop your own ACI modules using the [Cisco ACI Development Guide](https://docs.ansible.com/ansible/devel/dev_guide/developing_modules_general_aci.html)
- New ideas and brainstorming goes in the [community plan](https://github.com/ansible/community/wiki/Network%3A-ACI-Community-plan)

**HINT:** Functionality missing from the existing modules can be implemented using the idempotent **[aci_rest](http://docs.ansible.com/ansible/devel/modules/aci_rest_module.html)** module. And if you feel up to it, we made it quite easy to [create and contribute your own dedicated ACI modules](https://docs.ansible.com/ansible/devel/dev_guide/developing_modules_general_aci.html). Challenge accepted ?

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
