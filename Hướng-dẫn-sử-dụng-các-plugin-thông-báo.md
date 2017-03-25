### Cách gọi một thông báo dạng toast : 

```javascript
 $('body').pgNotification({
	style: 'flip',
	message: "Roger Federer", //nội dung
	position: "top-right", //vị trí
	timeout: 5000, // tự động tắt sau 5s
	type: 'info', // 'info', 'warning', 'success', 'danger' kiểu thông báo
	showClose: true
	
}).show();
```
> Tham khảo : http://pages.revox.io/dashboard/2.2.0/docs/partials/notification.html

### Sử dụng sweetalert : 

- Thông báo thành công
```javascript
 swal({
        title: "Thành công!",
        text: "Hoàn thành cập nhập",
        type: "success",
        confirmButtonText: "Tắt thông báo"
    });
```

- Thông báo lỗi
```javascript
swal({title: "Error!", text: "Here's my error message!", type: "error", confirmButtonText: "Cool"});
```

- Thông báo xóa

```javascript

 swal({
        title: "Bạn muốn xóa",
        text: "Xóa sẽ mất hết",
        type: "warning",
        showCancelButton: true,
        cancelButtonText: "Hủy",
        confirmButtonText: "Ok, xóa",
        closeOnConfirm: false,
    }, function () {
        swal("Deleted!", "Đã xóa thành công", "success");
    });

```

> Tham khảo : http://t4t5.github.io/sweetalert/