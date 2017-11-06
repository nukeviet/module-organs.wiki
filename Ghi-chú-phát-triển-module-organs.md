# Ghi chú phát triển module-organs
## Thêm cấu hình bắt buộc nhập thông tin email, số điện thoại của nhân sự mới trang admin

```sql
INSERT INTO `organ`.`nv4_vi_organs_config` (`config_name`, `config_value`) VALUES ('email_require', '0'), ('phone_require', '0');
```