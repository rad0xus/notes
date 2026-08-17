```
Credentials & Secrets first (highest ROI, lowest noise)
Sudo / Privileges / Capabilities
Interesting files & writable locations that can lead to creds or code execution
Network / Pivot related (especially on dual-homed hosts)
Kernel / Exploit Suggester (only if nothing else worked)
Everything else (processes, timers, containers, cloud, etc.)
```

### Search order:
```
/password
/Password
/PASS
/credential
/secret
/api[_-]?key
/token
/Extracting
/Interesting.*writable
/Sudo
/sudo
/Capabilities
/cron
/timer
/Writable
/places.sqlite
/cookies.sqlite
/formhistory
/.bash_history
/.mysql_history
/.ssh
/config.php
/wp-config
/database
/db
```

### Grep commands to filter noise:
#### 1. Kill the noise immediately
`grep -iE 'password|passwd|pwd|secret|credential|api.?key|token|aws_|azure_' lin | grep -v -E 'LS_COLORS|LC_|XDG_|mesa_shader|tracker|colord|PackageKit'`

#### 2. Only the high-value SQLite
`grep -E 'places\.sqlite|cookies\.sqlite|formhistory|logins\.json|key4\.db' lin`

#### 3. Sudo + capabilities
`grep -A 30 -E 'Sudo version|sudo|Capabilities' lin`

####4. Writable + interesting files (skip the css/js spam)
`grep -E 'Interesting.*writable|Writable|Interesting files' lin | grep -v -E '\.(css|js|woff|webp|png|jpg|svg|min\.)'`

#### 5. History files
`grep -E '\.bash_history|\.mysql_history|\.nano_history|\.python_history' lin`

#### 6. Only then look at exploit suggester if still stuck
`grep -A 50 'Linux Exploit Suggester' lin`
