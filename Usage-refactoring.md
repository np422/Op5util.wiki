## Usage refactor

Items in parenthesis will not be implemented with first release.

Underscore subcommands to add/remove/update defines relationships and should be
aliased so add host_hostgroup and hostgroup_host performs the same task, but
with the arguments in flipped order, as in the example below, all commands
should do the same task, and you can user whatever feels naturally for you.

```
op5util add host_hogroup web01-prd.domain.com webservers
op5util add hostgroup_host webservers web01-prd.comain.com
op5util update host -g webservers web01-prd.comain.com
op5util update hostgruop -m web01.prd.comian.com webservers
```

### Syntax diagram

```



                                                                          +---   --icon   -----------+
                                                                          +---  -g/--hostgroup   ----+
                                                                          +---  -c/--contactgroup  --+
                                                                          +---  -a/--alias  ---------+
              +-- update --+    +---  -n/--no-commit ---+                 ↓                          ↑
op5util -+----+-- add -----+----+-----------------------+---+--- host ----+---  -i/--ipaddr   -------+--- hostname
         |    +-- remove --+                                |
         |                                                  |                 +---  -s/--service ---+
         |                                                  |                 ↓                     ↑
         |                                                  +--- hostgroup ---+---  -m/--member  ---+--- hostgroup_name
         |                                                  |
         |                                                  +--- hostgroup_host -- hostgroup_name -- host_name
         |                                                  |
         |                                                  +--- (contactgroup)
         |                                                  +--- (contactgroup_member)
         |                                                  +--- (contactgroup_service)
         |                                                  +--- (contactgroup_host)
         |                                                  +--- (hostgroup_service)
         |                                                  +--- (host_service)
         |                                                  +--- (command)
         |
         +----- list ---+----------------------------+---+--- hosts
         |              ↓                            ↑   +--- host_services
         |              +---  -l/--long/--details ---+   +--- hostgroups
         |                                               +--- hostgroup_members
         |                                               +--- hostgroup_services
         |                                               +--- contactgroup
         |                                               +--- contactgroup_members
         |                                               +--- ...
         |
         +----- show ---+----------------------------+---+--- host ----------- host_name
         |              ↓                            ↑   +--- hostgroup ------ hostgroup_name
         |              +---  -l/--long/--details ---+   +--- (commmands) ---- command_name
         |                                               +--- host_service --- TBD
         |                                               +--- TBD
         +----- commit ------------ config/<empty>
         |
         +----- schedule ---+------ downtime (-t,-w,-c)
         |                  +------ checks
         |
         +----- status ---+----------------------------+---+--- all/<empty>
         |                ↓                            ↑   +--- hostname
         |                +---  -l/--long/--details ---+
         |
         +---- acknowledge -------- hostname
         |
         +---- (perfdata) --------- TBD
         |
         +---- autocomplete ---+--- bash/<empty>
         |                     +--- zsh
         |                     +--- tcsh
         |
         +--- help ------------+--- usage/<empty>
         |                     +--- command
         |                     +--- authentication
         |
         +--- authors ------------- show (ascii-art)

```

### Global options.

```
-n --no-commit
-f --output-format <json|text|(csv)|(pdf)|(png)> , default = text
-m --monitor
-p --password
-u --username
-v --verbose
```

The --no-commit flag and the possibility to choose output format are the new global options.
