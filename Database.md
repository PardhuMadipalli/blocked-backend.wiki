## Data access patterns

### users

- `select email, fullName, createdAt, status from users where status = ?`
- `select email, fullName, createdAt, status from users`
- `UPDATE users set status = ? where email = ?`
- `select id,secret,probehmac,status,administrator from users where email = ?` (user lookup)
- `update users set fullname=?, email=?, countrycode=? where id = ?` ([update contact of a user](https://github.com/openrightsgroup/Blocking-Middleware/blob/master/api/1.2/libs/services.php#L27C67-L27C67))

### probes (Isn't this deprecated?)[https://wiki.openrightsgroup.org/wiki/Censorship_Monitoring_Project_DB#Deprecated_Tables]
- `select * from probes where uuid=?`
- `UPDATE probes set enabled = ? where uuid = ?`
- `update probes set probeReqSent=probeReqSent+?,lastSeen=now() where uuid=?` ([update probe request](https://github.com/openrightsgroup/Blocking-Middleware/blob/master/api/1.2/libs/services.php#L57))
- `update probes set probeRespRecv=probeRespRecv+1,lastSeen=now() where uuid=?`
- `update probes set location=? where uuid = ?`
- `update probes set owner_link=? where uuid = ?`
- `update probes set userid=? where uuid = ?`


### ispreports
- `update isp_reports set status = ?, last_updated=now() where urlid = ?` (flag operation)
- BatchWrite: (unflag operation)
  - `update isp_reports set status = 'pending' last_updated = ?` condition_expression: `does_not_exist(submitted)`
  - `update isp_reports set status = 'sent' last_updated = ?` condition_expression: `exists(submitted)`

### blacklist
- `insert into blacklist {domain: ?}`
- `select * from blacklist`
- `delete from blacklist where domain = ?`

### urls
- `update urls set status=? where url = ?` [to be reviewed](https://github.com/openrightsgroup/Blocking-Middleware/blob/master/api/1.2/ctrl/admin.inc.php#L144)
- `insert into urls (URL, hash, source, url_type, tags, lastPolled, inserted) values (?,?,?,?, ?::varchar[], now(), now() )` ([check](https://github.com/openrightsgroup/Blocking-Middleware/blob/master/api/1.2/libs/services.php#L129))

### [isps](https://github.com/openrightsgroup/Blocking-Middleware/blob/master/sql/pg.schema.sql#L1093)
- `select name, queue_name, isp_type, regions from isps where queue_name is not null` (used when creating queues)