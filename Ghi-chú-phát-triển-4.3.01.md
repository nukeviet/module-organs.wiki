# Thêm phân quyền quản lý phòng ban

```sql
CREATE TABLE `nv4_vi_organs_admins` (
  `userid` int(11) UNSIGNED NOT NULL DEFAULT '0',
  `organid` int(11) NOT NULL DEFAULT '0',
  `admin` tinyint(4) NOT NULL DEFAULT '0',
  `add_content` tinyint(4) NOT NULL DEFAULT '0',
  `edit_content` tinyint(4) NOT NULL DEFAULT '0',
  `status_content` tinyint(4) NOT NULL DEFAULT '0',
  `del_content` tinyint(4) NOT NULL DEFAULT '0',
  UNIQUE KEY userid (userid,organid)
) ENGINE=MyISAM;
```