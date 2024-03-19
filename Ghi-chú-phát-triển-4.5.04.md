## Cập nhật giao diện

Copy themes/default/modules/organs/detaiper.tpl qua giao diện của bạn và kiểm tra CSS lại bởi có nhiều thay đổi

## Sửa theme.php

Nếu có themes/theme-cua-ban/modules/organs/theme.php mở nó làm như sau:

### Chỉnh hàm vieworg_gird

Tìm hàm `vieworg_gird` trong nó tìm `$person['birthday'] = date('d/m/Y', $person['birthday']);` sửa lại thành `$person['birthday'] = $person['birthday'] ? nv_date('d/m/Y', $person['birthday']) : '';`

Tìm
```php
            $xtpl->parse('main.person.loop');
```
Thêm lên trên
```php

            if (!empty($person['birthday'])) {
                $xtpl->parse('main.person.loop.birthday');
            }

```

### Chỉnh hàm vieworg_catelist

Tìm hàm `vieworg_catelist` bên trong nó tìm `$person['birthday'] = date('d/m/Y', $person['birthday']);` sửa lại thành `$person['birthday'] = $person['birthday'] ? nv_date('d/m/Y', $person['birthday']) : '';` có khoảng 2 dòng như vậy

## Sửa themes/default/modules/organs/vieworg_gird.tpl

Tìm `{ROW.position}<br /> {ROW.birthday}` thay lại thành `{ROW.position}<!-- BEGIN: birthday --><br /> {ROW.birthday}<!-- END: birthday -->`

## Sửa themes/default/modules/organs/viewsearch.tpl

Tìm 
```html
                    {ROW.position}
                    <br />
                    {ROW.birthday}
```
Thay lại thành
```html
                    {ROW.position}<!-- BEGIN: birthday --><br />{ROW.birthday}<!-- END: birthday -->
```