## Cập nhật giao diện

Copy themes/default/modules/organs/detaiper.tpl qua giao diện của bạn và kiểm tra CSS lại bởi có nhiều thay đổi.   
CSS bổ sung đoạn:
```css
.d-flex {
    display: flex;
}

.d-flex .flex-avatar {
    flex-grow: 0.5;
}

.d-flex .flex-des {
    flex-grow: 1;
}

.font-size-h2 {
    text-transform: uppercase;
    font-size: 20px;
    margin-bottom: 10px;
    margin-top: 10px;
}

.font-size-h2 span {
    border-bottom: 3px solid #333;
}

.flex-des p{
   margin-bottom: 5px;
}

.d-grid {
    display: grid;
    padding-left: 0px;
    grid-template-columns: 1fr 1fr;
}

ul.d-grid > li{
    margin-bottom: 5px;
}

.text-break {
    word-break: break-word;
}

.flex-avatar .img-thumbnail {
    background-color: transparent !important;
}

@media (max-width: 549.98px) {
    .flex-dir {
        flex-direction: column;
    }
    .flex-des h2{
        display: block !important;
    }
    .d-grid {
        grid-template-columns: 1fr;
    }
}
```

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