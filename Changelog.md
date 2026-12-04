# Changes to rhel8CIS

## CIS Benchmark 4.0.0

### December 2026 - QA fixes

- 1.1.1.x, 3.2.x: modules unloaded, in-use modules set reboot required
- 1.1.1.11: discovery script follows the benchmark, warning only when modules need review
- 1.1.2.1.2 - 1.1.2.1.4: tmpfs /tmp from fstab gets the mount options
- 1.3.1.3 - 1.3.1.5: python3-libselinux installed, SELinux tasks skipped in check mode without it
- 1.3.1.6: unconfined services discovery reports command errors
- 1.8.6: XDMCP Enable line commented out in the xdmcp section only
- 2.1.22: X window server kept when rhel8cis_desktop_required
- 2.4.1.x: rsyslog installed in prelim so cron directory modes hold
- 3.1.2: wireless driver modules disabled, deny-listed and unloaded
- 4.1.6: loopback rich rules written as permanent only
- 4.1.7: firewalld zone review loop syntax fixed
- 5.1.x: sshd settings set in the global section, Match blocks untouched
- 5.3.2.1: authselect custom profile edits skipped in check mode until the profile exists
- 5.4.1.x: discovery tasks report command errors
- 5.4.2.1: extra UID 0 accounts locked with the user module
- 5.4.2.2: non-root GID 0 users moved to their own group, not removed
- 5.4.2.2: UID 0 accounts and accounts with home / or /root left in GID 0 with a warning
- 5.4.2.3: tagged audit
- 6.1.2, 6.1.3, 6.2.1.2.3, 7.2.8: package-dependent tasks skipped in check mode until the package is installed
- 6.3.3.6: privileged command rules kept on tag-filtered runs
- 6.3.4.2 - 6.3.4.4: every file in the audit log directory fixed
- 7.1.11: world-writable and sticky-bit finds use the benchmark mount filter and exclusions
- 7.2.x: discovery tasks report command errors
- 7.2.9: dot file tasks skipped when there are no interactive users
- mount option handlers keep the fstab source, type, dump and passno
- auditd immutable state read from the kernel
- Restart rsyslog and journal upload handlers skipped in check mode without the package
- unused Update auditd rules handler removed
- 60-disable_ipv6.conf: VLAN interface names written with a slash
- initrd sysctl compare uses sha256sum
- journald SystemKeepFree 500M, RuntimeKeepFree 50M
- UID_MIN and UID_MAX fall back to defaults when unset
- discovered UID_MIN and UID_MAX passed to the audit
- rhel8cis_sshd_config_file passed to the audit
- previous audit content no longer removed before copy
- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: aws-actions/configure-aws-credentials 6.3.1
- ci: Dependabot update target set
- README: pipeline badges read the published results

### November 2026 - QA fixes

- playbook user lock check matches the exact username
- lock and password asserts skipped for users in rhel8cis_sudoers_exclude_nopasswd_list
- crypto policy module assert checks rhel8cis_additional_crypto_policy_module
- allowed crypto policy module names match the module templates
- interactive users exclude /usr/bin/false and match whole account names
- compliance facts directory mode relative symbolic
- Rebuild grub handler failures no longer hidden
- auditd immutable rules change requests a reboot
- Restart auditd handler skipped in containers
- 98-auditd_exception.rules excludes only the listed users
- route flush handlers added, sysctl -w command
- initrd rebuilt when its sysctl files differ, with rhel8cis_disruption_high
- /tmp handlers moved to remount_tmp.yml, tmp.mount enabled and unmasked
- /tmp remount fails on errors other than busy; busy warning sets reboot required
- tmp.mount template Options line fixed
- check_mode false on read-only discovery tasks
- automated and manual tags on all controls
- 1.1.1.11: discovery script runs in check mode
- 1.1.2.x.1: missing separate partition warnings fire
- 1.4.1: no_log on bootloader password
- 1.4.2: /boot/grub2 files set root:root 0600 (https://github.com/ansible-lockdown/RHEL9-CIS/issues/479) - Thank you @rajsshah86
- 1.5.1: hard core lines in limits.conf and limits.d commented out
- 1.6.x, 5.1.8, 5.1.17: crypto policy applied when the module is missing from the current policy
- 2.1.7, 2.1.15, 2.1.18: automated tag spelling
- 2.1.19: nginx-plus removed with nginx (as RHEL9-CIS https://github.com/ansible-lockdown/RHEL9-CIS/issues/483) - Thank you @JoannaSeen
- 2.3.3: chronyd -u root removed
- 3.1.1: grubby runs when any boot entry lacks ipv6.disable=1
- 3.1.2: wireless adapter check uses find output
- 4.1.4: target read from rhel8cis_active_firewall_zone only, ssh allowed before the target changes
- 4.1.4: no-op permanent zone task removed
- 5.2.2: !use_pty removed from sudoers files
- 5.2.4: NOPASSWD exclusion matches whole names from rhel8cis_sudoers_exclude_nopasswd_list
- 5.2.6: timestamp_timeout matched with spaces and negative values
- 5.3.2.1: authselect select keeps features enabled on the current profile
- 5.3.2.2 - 5.3.2.4: features added with authselect enable-feature
- 5.3.2.5: missing pam_unix entries reported as a warning
- 5.3.x: authselect handlers flushed after the PAM controls
- 5.3.3.1.x, 5.3.3.2.x, 5.3.3.3.x: PAM option removal keeps the control field and line tail
- 5.3.3.1.3: even_deny_root and root_unlock_time removed in one run
- 5.3.3.3.3: use_authtok added to pam_pwhistory
- 5.3.3.4.x: pam_unix nullok, remember, hash and use_authtok edits ported from RHEL10-CIS
- 5.4.1.x, 5.4.2.7, 5.4.2.8, 7.2.2: user module never creates a home directory
- 5.4.1.5: INACTIVE default matched exactly
- 5.4.2.1: UID 0 accounts other than root locked
- 5.4.2.2: GID 0 account names matched exactly, removed accounts dropped from user lists
- 5.4.2.3: GID 0 group names matched exactly
- 5.4.2.5: root PATH checks read the PATH value, warn on empty, trailing or current directory
- 5.4.2.6: /root/.bashrc umask set
- 5.4.2.7: system accounts selected by UID below UID_MIN or 65534, playbook user skipped
- 5.4.2.7: accounts set to nologin dropped from the interactive user list
- 5.4.3.1: nologin lines in /etc/shells commented out
- 5.4.3.3: weak umask values tightened, login.defs UMASK set by lineinfile
- 6.2.3.1: log file discovery returns paths, symlinked logs accepted
- 6.2.3.1: lastlog, wtmp, btmp file classes match the benchmark list
- 7.1.5 - 7.1.8: shadow and gshadow files mode 0000
- 7.1.11: sticky bit set per directory, world writable files no longer touched
- 7.1.13: SGID removed with SUID
- 7.2.2: empty password accounts locked per user
- 7.2.7: duplicate group names read from the group database
- 7.2.8: home directories created for interactive users only
- 7.2.8: excess permissions removed, ACLs skip homes that do not exist
- 7.2.9: dot file owner matched by exact home path
- workflow actions pinned to release tags, actions.lock and dependabot for github-actions
- audit content directory removed before copy, archive or get_url
- audit_system_type Workstation passes -w to run_audit.sh
- pre and post audit summaries not captured in check mode
- audit_conf_source example URL names RHEL8-CIS-Audit
- audit vars bridge: disruption_high, force_user_*, sudoers_exclude_nopasswd_list, system_users_shell, dotperm_ansiblemanaged
- audit vars bridge: rhel8cis_playbook_user from the connecting user
- audit vars bridge: rule toggle section end marker
- 4.1.5, 4.1.6 loopback zone set by rhel8cis_loopback_firewall_zone; 4.1.6 rich rules added to the loopback zone
- 5.4.3.3 umask set in /etc/profile.d/60_default_umask.sh
- rhel8cis_user_skip_list default made a list
- 5.3.3.x: authselect profile edits skipped with a warning when the custom profile is missing
- 5.3.2.3, 5.3.2.4: enable-feature not run in check mode
- 1.6.x, 5.1.8, 5.1.17: crypto policy change check works when 1.6.x discovery is skipped
- 6.1.1: AIDE database rebuilt when older than rhel8cis_aide_db_file_age
- 3.1.1: IPv6 sysctl file lists interfaces in sorted order
- 1.5.2 - 1.5.8: only non-compliant sysctl lines commented out, in sysctl.conf and sysctl.d
- 1.5.x: template task names match their control
- 5.1.x: sshd_config regexps match active lines only
- 5.1.x: sshd_config settings inserted before Include and Match
- 5.1.6: title aligned to the benchmark
- 5.1.7: Banner added when absent, validated
- 5.1.10: DisableForwarding set once and restarts sshd
- 6.2.1.2.3: skipped when systemd-journal-remote is not installed
- 6.2.1.2.4: units stopped only when systemd-journal-remote is installed
- 6.3.4.2: audit log file mode removes user execute
- task titles aligned to the benchmark
- 6.3.4.5 - 6.3.4.7: one register per control
- 1.4.2, 1.5.9, 1.5.10, 1.8.x: relative symbolic modes
- task vars placed after the module
- molecule: role_name renamed to molecule_role_name (read-only variable)

## Benchmark 4.0.0

### Oct 2026 Updates

- 2.1.10 title and tags corrected to nis server
- 1.8.7 title corrected to Xwayland
- 1.8.7 WaylandEnable line and [daemon] insertafter fixed
- 2.1.22 rule tag corrected
- level tags aligned to v4.0.0 for 1.1.1.9, 1.2.1.5, 1.8.5, 3.2.2, 3.2.3, 3.2.5, 3.3.2.1, 3.3.2.2, 5.1.11, 6.3.3.15
- 2.1.21 disruption_high variable prefix fixed
- 1.2.1.5 install_weak_deps regexp fixed
- 6.2.1.1.1, 6.2.1.1.2 patch tag added
- container discovery guarded for undefined virtualization_type
- bare ansible_env, ansible_local, ansible_interfaces moved to ansible_facts
- parse_etc_password and 6.2.2.6 registers renamed to prelim_/discovered_
- site.yml hosts variable added
- README rendered from canonical template
- 6.3.1.2 audit=1 only applied when missing, stops reboot every run
- 5.3.2.1 authselect select only when profile or features differ
- 6.2.1.1.3 journald.conf path fixed
- 6.2.1.1.4 retired v3 logging-system task removed
- replace/lineinfile failed_when idiom fixed in 1.5.9, 1.5.10, 3.3.1.13, 6.2.1.1.3
- 7.1.12 find path and exclude expression order fixed
- 5.4.1.1 discovery and 5.4.1.2 password_expire_min fixed
- 6.1.2 aidecheck timer templates added
- 6.2.1.2.2 notifies journal upload restart
- crypto policy handler guarded for undefined register
- vars/is_container.yml regenerated for v4.0.0
- podman connection added to container discovery
- 1.2.1.x repo discovery runs if either 1.2.1.2 or 1.2.1.3 is enabled
- 1.2.1.3 repo_gpgcheck regexp fixed
- prelim audit package install gated on 6.3.1.1
- prelim interactive users initialised when none exist
- 5.4.2.5 root PATH lookup works without sudo
- company name updated to MindPoint Group - A Quantum Sky Company
- 5.3.2.1 task key order fixed
- 7.1.13 SUID/SGID find expression fixed
- 3.2.x modprobe loops split per line, modules unloaded
- 1.2.1.x repo discovery tagged patch
- prelim IPv6 and auditd.conf writes no longer tagged always
- 6.2.1.1.2 tmpfiles override check fixed
- 1.5.8 find uses kernel.randomize_va_space
- failed_when list membership fixed in 6.2.3.x, 6.3.4.x, 7.1.x, 7.2.x
- dead pwck pipe removed from 7.2.x
- manual/automated tags aligned to v4.0.0 for 7 controls
- 5.3.2.2, 5.3.2.3 remediation tasks named PATCH
- 1.8.2 banner dest renamed 60-banner-message
- auditd.yml octal mode made symbolic
- register order fixed in 8 tasks
- prose comments removed from task and handler files
- defaults section comments and 5.1.11 toggle order fixed
- community.crypto removed; rpm_gpg_key removed
- molecule scenarios run the audit; localhost converge toggle updated
- checkout pinned to v7.0.0; .gitignore extended
- 5.3.1.x package facts and 6.3.3.x summary tasks tagged

### Aug 2026 Updates

- audit layout improvements for easier override defaults/main/audit.yml
- section_1/main.yml titles updates
- cis_1.5.x.yml regex fixes
- cis_1.3.1.yml conditionals updates
- templates and references desktop dconf and journald
- dot notation updates for ansible_facts
- 5.2.4 password assert in tasks/main.yml now carries level2 tags - it was untagged so it
  was excluded from every tagged run, including the level2 run it belongs in
  - RHEL10-CIS #105 (@mindrb)
- crypto policy now applied when only rhel8cis_crypto_policy changes - 1.6.1 is a debug
  task so it never reported changed and never notified its handlers
  - RHEL10-CIS #111 (@priteau)
- cis_1.5.x.yml no longer edits vendor or redundant system files
  - coredump tasks moved off /usr/lib/systemd/coredump.conf (RPM owned, reverted on package
    update) to /etc/systemd/coredump.conf - the vendor path does not exist on AlmaLinux 8 so
    those tasks were a silent no-op
  - removed the /etc/security/limits.conf edit - tested on alma8_bios, limits.d overrides
    limits.conf so the drop-in already wins and the edit was redundant
  - the /etc/sysctl.conf edits are KEPT - tested, sysctl.conf overrides sysctl.d so removing
    them would let a pre-existing entry silently defeat the CIS value - but they now comment
    the line out rather than delete it, preserving the admin's content
  - RHEL10-CIS #108 (@mindrb)
- sysctl cleanup tasks now notify Reload sysctl directly - neutralising a conflicting entry
  changed the file but never re-applied it, so the running kernel kept the wrong value until
  reboot. Sysctl update required alone was not enough: it sets a fact consumed by
  POST | Update sysctl, which has already run by the time handlers flush
- README updates and updated contributing and contributors

### July 2026 QA Updates

- updated min_ansible_version 2.11.1 -> 2.16.1; added Tyto Athene company suffix
- LICENSE: fixed company casing Mindpoint -> MindPoint
- README.md: rebranded Twitter badge to X (x.com/AnsibleLockdown)
- CONTRIBUTING.rst: corrected header to "Contributing to Ansible-Lockdown Projects"
- templates/etc/systemd/system/tmp.mount.j2: fixed typo "YOUR CHANGED" -> "YOUR CHANGES"
- tasks/section_3/cis_3.1.x.yml: fixed notify "Systemd_daemon_reload" -> "Systemd daemon reload"
- tasks/prelim.yml: converted 4 single-item when: lists to inline format; renamed discover_wireless_adapters -> discovered_wireless_adapters
- tasks/fetch_audit_output.yml: converted single-item when: list to inline format
- tasks/section_1/cis_1.1.1.x.yml: converted single-item when: list to inline format
- tasks/section_5/cis_5.1.x.yml: converted single-item when: list to inline format
- tasks/section_5/cis_5.3.2.x.yml: converted single-item when: list to inline format
- .gitignore: added secret key patterns and QA artifact patterns
- .github/workflows: removed export_badges_ task not required and update_galaxy.yml (public-only)
- .github/workflows: updated actions/checkout from @v4 to @v7
- RHEL8-CIS-Audit/vars/CIS.yml: benchmark_version '4.0.0' -> 'v4.0.0'; rhel8cis_legacy_boot true -> false; rhel8cis_set_boot_pass true -> false
- RHEL8-CIS-Audit/run_audit.sh: BENCHMARK_VER 4.0.0 -> v4.0.0
- 1.1.2.x.1 updates to AUDIT
- pipefail added and fixed legacy
- wireless prelim moved to task
- new var rhel8cis_temp_exec_location: /var for 1.1.1.11
- audit template renamed lockdown_audit.yml.j2
- ansible_facts dot notation changed to ansible_facts['packages']
- Changed location of goss binary download to krameff to adopt newer features and remove outstanding known issues
- bumped actions/checkout version
- tasks/section_1/cis_1.5.x.yml: fixed 1.5.8 toggle gate referencing rhel8cis_rule_1_5_1 instead of rhel8cis_rule_1_5_8
- tasks/section_6/main.yml: added missing import_tasks for cis_6.2.3.x.yml (6.2.3.1 logfile permissions was never running)
- tag typo fixes
- fixed variable naming and audit aligned
- unique vars
- unnecessary files removed
- audit and remediate vars aligned no more sub vars
- Logic for mask and stopped for 2.1.x controls
- 1.2.1.1 updated gpg key logic

### 2026 February QA Updates

- Spelling fixes
  - vars/is_container.yml: "dependant" -> "dependent", "enviroment" -> "environment"
  - defaults/main.yml: "thier" -> "their"
  - tasks/section_2/cis_2.1.x.yml: "ngnix.service" -> "nginx.service"
- Grammar fixes
  - tasks/prelim.yml: "is not exist" -> "does not exist" in SSH Config task names
  - tasks/prelim.yml: Capitalized "Set" in task names for consistency
  - defaults/main.yml: "need to access to" -> "need access to"
  - defaults/main.yml: Added missing spaces before parentheses in comments
- Task name corrections
  - tasks/section_1/cis_1.1.1.x.yml: Fixed incorrect "Disable usb" to "Disable udf" (1.1.1.8)
  - tasks/section_1/cis_1.1.1.x.yml: Fixed incorrect "Disable usb" to "Disable firewire-core" (1.1.1.9)
  - tasks/section_2/cis_2.4.1.x.yml: Removed double spaces in cron task names (2.4.1.6, 2.4.1.7)
- Control 3.1.1
  - Added better sysctl logic to disable IPv6
  - Added option to disable IPv6 via sysctl (original method) or via the kernel
- Complete rewrite
- Many controls moved sections and renumbered
- new services added to be removed/updated
- handlers renamed
- audit improved
- workflow updates
- Ability to create use your own hashed password
- company name update

## Benchmark v3.0.0

### 3.2.1 Updates
- Control 3.1.1
  - Added better sysctl logic to disable IPv6
  - Added option to disable IPv6 via sysctl (original method) or via the

## Oct 25
- workflow updates
- #499 thanks to @polski-g
- #501 thanks to @vfroes
- audit template using benchmark_version variable
- audit rules not work through validation for ARM64 vs AMD64
- 1.4.2. titles changed
- Change_require_reboot notify changes to Set_reboot_required
- lint and typo updates

### 2.2 Updates

August 2025
- Addresses #496 - Tyto fix on handler Remount_tmp
- Addresses #492 - Update find logic on 5.1.4
- Addresses #485 - Update logic on prelim and task 6.2.9 when logic
- Addresses #488 - Update command vs shell modules
- Addresses #451 - Update tasks/1.6.x with handler, prelim and vars logic

### 3.2.0 Updates

Update to audit_only to allow fetching results
resolved false warning for fetch audit

July 2025 QA Fixes
- Addresses #451 - Update tasks/1.6.x with handler and vars logic

May 2025 QA Fixes
Thank you @tgoetheyn
- 1.2.5 => fix typo in tag
- 3.2.3 => is about rds kernel module
  fixed typo `rpc` to `rds`
- 3.3.4 => remove tag `rule_3.3.3`
- 5.1.4 => remove tailing quotes
- 5.2.3.7 => fix typo in tag

Thank you @poliski-g
- Fixes and improvements are based on PRs #473, #475, #476 from RHEL8-CIS

Linting updates new lint config and applied
spacing updated
pre-commit updates
many bugs and typos fixed
authselect improvements
variable renaming

https://github.com/ansible-lockdown/RHEL8-CIS/pull/423
https://github.com/ansible-lockdown/RHEL8-CIS/issues/425
https://github.com/ansible-lockdown/RHEL8-CIS/pull/426
https://github.com/ansible-lockdown/RHEL8-CIS/pull/427
https://github.com/ansible-lockdown/RHEL8-CIS/pull/428
https://github.com/ansible-lockdown/RHEL8-CIS/pull/429
https://github.com/ansible-lockdown/RHEL8-CIS/issues/433
https://github.com/ansible-lockdown/RHEL8-CIS/issues/434

### 3.1.2 updates August 2024

new workflow
audit updates
authselect rewrite
thanks to @msachikanta, @fgierlinger, @bantify, @txdavec, @csabapatyi @dirkvdplas, @karlg100 and @devallan for issues and fixes
now able to run audit on ARM64 although not officially supported by CIS feedback needed
audit binary update to 0.4.8

## 3.0.0 based on CIS 3.0.0

### This is not an upgrade for CIS v2.0.0 due to the number of changes treat as a new baseline

### Changes and improvements (March24)

Changes to variable naming for those variables discovered
some lint updates

thanks to @bbaassssiiee

- #353
- #354
- #359
- #360
- #361
- #363
- #364
- #365

Audit and audit_only changed to run prior to any significant changes

#### Initial

Inline with new CIS baseline
Rewrite and ordering of nearly all controls
Many new controls added
Authselect is now used to setup pam options
Min ansible version now 2.11.1

- variable audit_only - ability to run audit only without remediate
- New ansible-lint layout
- New variable rhel8cis_disruption_high - found in defaults/main.yml default false

## 1.5.14 based on CIS v2.0.0

- audit updates
  - pre and post and format type updates
  - #323 thanks to @cobrin preserve copied audit files permissions
  - python 3 only

- journald
  - #320 thanks to @bbbbaassiieeee set files even if rsyslog chosen

- home directories files change links
  - #322 thanks to @mballon

## 1.5.13

- Improvements for workflow and new pipeline methods
  - README updated with badges and labels to use the new workflow
- pre-commit added and several checks, pre-commit-ci added to repo to ensure content
  - README updated
- [#306](https://github.com/ansible-lockdown/RHEL8-CIS/issues/306) thanks to @bbaassssiiee

- some linting on files

## 1.5.12

- [#304](https://github.com/ansible-lockdown/RHEL8-CIS/issues/304)
  - improve passwd check for user only is using sudo thanks to manish on discord community for highlighting issue.

## 1.5.11

thanks to @bbaassssiiee

- removed legacy tcp_wrappers information
  - [#298](https://github.com/ansible-lockdown/RHEL8-CIS/issues/298)
- disable ipv6 options
  - [#299](https://github.com/ansible-lockdown/RHEL8-CIS/issues/299)
  - disable ipv6 for sshd - rhel8cis_ipv6_sshd_disable: false (default) - added to prelim
  - disable ipv6 for chrony - rhel8cis_ipv6_chrony_disable: false (default) - added to prelim
  - turn off ipv6 for localhost - rhel8cis_ipv6_disable_localhost: false (default) - refer https://access.redhat.com/solutions/8709

## 1.5.10

Updates to container discovery and usage within benchmark

- linting
- aligned ansible version to 2.10.1 +
- thanks to @bbaassssiiee
  - [#295](https://github.com/ansible-lockdown/RHEL8-CIS/issues/295) crypto policy option updates
  - [#296](https://github.com/ansible-lockdown/RHEL8-CIS/issues/296)

## 1.5.9

thanks to @bbaassssiiee

- Option to minimise installed kernels further
- [#287](https://github.com/ansible-lockdown/RHEL8-CIS/issues/287)
  - new variables as part of rule_1.9

  ```sh
    rhel8cis_apply_installed_kernel_limit: false
    rhel8cis_installed_kernel_limit: 2
    ```

thanks to @Thulium-Drake

- [#286](https://github.com/ansible-lockdown/RHEL8-CIS/issues/286)
  - revert back to shell due to system impact

## 1.5.8

thanks to @crayeth

- [#278](https://github.com/ansible-lockdown/RHEL8-CIS/issues/278)
  - Added new options to allow ipv6 rules if required although ipv6 disabled
  - ```rhel8cis_ipv6_sysctl_force```
  - default: true

thanks to @bbaassssiiee

- [#279](https://github.com/ansible-lockdown/RHEL8-CIS/issues/279)
- [#280](https://github.com/ansible-lockdown/RHEL8-CIS/issues/280)
- [#281](https://github.com/ansible-lockdown/RHEL8-CIS/issues/281)
- [#284](https://github.com/ansible-lockdown/RHEL8-CIS/issues/284)
  - new option to allow manual changes to pamd files without using authconfig
  - ```rhel8cis_5_4_2_risks```  need sto be set to ACCEPT to run
  - default: NEVER

## 1.5.7

- lint updates
- command to shell module changes
- README updates
- lint standards
- [#247](https://github.com/ansible-lockdown/RHEL8-CIS/issues/247)
  - thanks to @boris-stojnev

## 1.5.6

- updates to yamllint to increase galaxy score - doesn't honour local files or exclusions
- removed blank lines from all

## 1.5.5

- improved conditional for 1.1.2.1
- updated audit git branch now runs correct version
- added var for benchmark_version

## 1.5.4

Many thanks to @dulin-gnet and community feedback on this one
Changed default to not follow symlinks due to number of issues it has been causing.
Can still be changed using the new variable rhel_08_6_2_9_follow_home_symlinks

- [#252](https://github.com/ansible-lockdown/RHEL8-CIS/pull/252)

## 1.5.3

Issues.

- [#243](https://github.com/ansible-lockdown/RHEL8-CIS/issues/243)
- [#244](https://github.com/ansible-lockdown/RHEL8-CIS/issues/244)
- [#245](https://github.com/ansible-lockdown/RHEL8-CIS/issues/245)
- [#248](https://github.com/ansible-lockdown/RHEL8-CIS/issues/248)
- [#249](https://github.com/ansible-lockdown/RHEL8-CIS/issues/249)
- [#250](https://github.com/ansible-lockdown/RHEL8-CIS/issues/250)
- warning method update
- various vars not used removed
- Initial Oracle files added - requires feedback

## 1.5.2

- change of varlog_location variable name to sudolog_location
- update to blacklist checks for related modprobe files
- update to spacing in sudo_log
- update to 32b check for kernel_module keys 4.1.3.19

## 1.5.1

- Linting updates
- Allow /dev/null folders in 6.2.10
- #232 pam_unix.so remember flag in section 5.5.3 and 5.5.4
- #235 rule 2.2.18 - nfs-utils should be changed to mask nfs-server
- #236 rule 2.2.19 - should be changed to mask rpcbind service and rpcbind.socke

## 1.5.0

- Changed include_tasks to import_tasks to resolve using tags for levels
- #209 5.6.5 rewrite umask settings
- #220 tidy up and align variables
- #226 Thanks to Thulium-Drake
  -Extended the auditd config required value for auditd space left percentage (not part of CIS Benchmark but required fopr auditd to run correctly in some cases)

- #227 thanks to OscarElits
  - chrony files now RH expected locations
- #228 Thanks to benbulll
  - audit binary copy var missing

## 1.4.0

- workflow improvements
- auditd alignment
  - tftp client
  - default location moved from /var/tmp to /opt
- linting
  - new .ansiblelint
  - boolean standards
  - general linting improvements

## 1.3.9

- tidy up become statements

Improvements for idempotency

- update to auditd template
  - uses facts and template new variable
    - update_audit_template (default false)
- 3.4.1.5 discovery improvement
- 5.6.1.4 discovery improvement
- warning count added to summary at end of playbook
- Added support for Almalinux
- Added support for Rocky

## 1.3.8

Issues

- #185 thanks to @flwitten rsyslog and journald work
- #189
- #190 being addressed thanks to @ztmr - any feedback helpful on this one
- #196 #200 thanks to @Thulium-Drake
- #203 thanks to @scottdoane
- #204 thanks to @ccravens
- #206 flush handler tidy up

## improvements

- Dynamic UID discovery
- Several title updates and alignments
- Logic and idempotence improvement
- Tag updates and fixes
- Removed config no longer used
- Dynamic container discovery
- Update container variables and usage

## 1.3.7

Issues

- thanks to @ccravens
  - #160 & #183 - Please not this changes the variable for the aide cron job from /etc/crontab - manual tidy up maybe required.
- thanks to @flwitten
  - #180 - update to assert in main.yml and 1.4.1 conditional update
  - #181 - 1.8.5 typo resolved
  - #182 - 1.2.2 fixed variable and enhanced gpg check with vendor key

Improvements

- changed crypto to DEFAULT in defaults/main and updated as allowed option
- 3.4.1.2 - removed enabled option as errors if masked and enable option
- workflow added branch option to issues.

## 1.3.6

- Issues
  - #164
  - #165
  - #168
  - #176

## 1.3.5

- Update to V2.0.0
  - many changes inline with new benchmark requirements please refer to official docs

## 1.3.4

- CentOS no longer supported due to moving to Stream updates
- Rocky and AlmaLinux tested and working
- #155 thanks to RayMcAdmin
- #156 thanks to Thulium-Drake

## 1.3.3

- update to audit script
  - variable for audit OS agnostic
  - removal of included library module (not required)

- Issues included
  - #135 - running levels - upadted tags
  - #138 - auditd immutable
  - #139 - 5.2.13 valus updated
  - #140
  - #141 - check mode update
  - #142
  - #143 - labels added
  - #144
  - #146 - undefined variable added
  - #147 - removed warn statement
  - #149 - shell timeout

## 1.3.2

- issues with crypto policies on ec2 - added skip for rules if system_is_ec2 variable
  - cis_1.10  ## Change crypto breaks installing products
  - cis_1.11  ## Change crypto breaks installing products

## 1.3.1

- CIS 1.0.1 updates
- Added Issue and PR templates
- Added better reboot logic
- Added options to ensure idempotence
- Enhanced flush handlers
- Typo fixes
- mount check improvements
- Linting fixes
- Added systemd tmp mount
- Added systemd tmpfs block
- #110 tmp.mount support
  - thanks to @erpadmin

## 1.3

- extensions to LE audit capability
- more lint and layout changes
- sugroup assertion added 5.7
- added extra logic variable to authselect/config section 5.3 related
- AlmaLinux and Rocky tested (comments in readme - also rsyslog installed at build or will fail)
- section 1.1 mount work has been rewritten and systemd tmp mount options added

## 1.2.3

- #117 sugroup enhancements
  - thanks to @ihotz
- #112 use of dnf module not shell
  - thanks to @wolskie

## 1.2.2

- #33 mkgrub missing variable issues - efi and bios path resolution
  - thanks to @mrampant & @mickey1928geo
- #102 2.2.2 xorg pkg removal extended
  - thanks to @RosarioVinoth
- #104 5.4.1 pwquality logic
  - thanks to @RosarioVinoth
- #107 Idempotence improvement for 4.1.1.3 and 4.1.1.4
  - thanks to @andreyzher
- lint changes and updates to sync with ansible-galaxy

## v1.2.1

- bootloader and default variables
- empty strings lint updates
- #87
- rule 6.1.1 - audit only - outputs file discrepancies to {{ rhel8cis_rpm_audit_file }}
- #88
- checkmode_improvements added to relevant tasks
- PR #96
- crypto policy idempotency

## v1.2.0

- #86
- Adding on the goss auditing tool
- remove deprecated warnings
- format and layout
- general improvements
- readme updates
- use ansible package_facts
- #90
- cis fix - nfs-server not nfs
  - Thanks to danderemer
