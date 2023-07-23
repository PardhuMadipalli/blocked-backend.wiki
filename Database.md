## Data access patterns

### users

- `select email, fullName, createdAt, status from users where status = ?`
- `select email, fullName, createdAt, status from users`
- `UPDATE users set status = ? where email = ?`

### probes
- `UPDATE probes set enabled = ? where uuid = ?`

### ispreports
- `update isp_reports set status = ?, last_updated=now() where urlid = ?` (flag operation)
- BatchWrite: (unflag operation)
  - `update isp_reports set status = 'pending' last_upadted = ?` condition_expression: `does_not_exist(submitted)`
  - `update isp_reports set status = 'sent' last_upadted = ?` condition_expression: `exists(submitted)`

### blacklist
- `insert into blacklist {domain: ?}`
- `select * from blacklist`
- `delete from blacklist where domain = ?`

### urls
- `update urls set status=? where url = ?` [to be reviewed](https://github.com/openrightsgroup/Blocking-Middleware/blob/master/api/1.2/ctrl/admin.inc.php#L144)