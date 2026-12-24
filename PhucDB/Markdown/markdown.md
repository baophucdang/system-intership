# 1. Giới thiệu
Mardown được sử dụng để xuất văn bản thô trên trình duyệt nhưng các ngôn ngữ đánh dấu khác lại có thể giao tiếp trực tiếp với máy tính. Đơn cử như `XML` là một ngôn ngữ đánh dấu văn bản mà cả con người lẫn máy móc có thể đọc được
# 2. Cách sử dụng MarkDown
## 2.1 Tiêu đề - Heading
Tạo tiêu đề bằng cách thêm # vào đầu dòng tiêu đề
Một dấu # tương ứng với 1 cấp của tiêu đề
Ví dụ: 
`# Tiêu đề cấp 1`
`## Tiêu đề cấp 2`
`### Tiêu đề cấp 3`
`#### Tiêu đề cấp 4`
Kết quả:
# Tiêu đề cấp 1
## Tiêu đề cấp 2
### Tiêu đề cấp 3
#### Tiêu đề cấp 4

## 2.2 Chữ in nghiêng, in đậm
### 2.2.1 In nghiêng
Thêm dấu * hoặc _ trước và sau văn bản cần in nghiêng
VD:
`*Từ cần in nghiêng*`
`_Từ cần in nghiêng_`
Kết quả:
*Từ cần in nghiêng*
_Từ cần in nghiêng_
### 2.2.2 In đậm
Thêm 2 dấu * hoặc _ trước và sau văn bản cần in đậm
VD:
`**Từ cần in đậm**`
`__Từ cần in đậm__`
Kết quả:
**Từ cần in đậm**
__Từ cần in đậm__
### 2.2.3 In đậm và in nghiêng
Thêm 3 đấu * hoặc _ trước và sau văn bản cần in đậm và in nghiêng
VD:
`***Từ cần in đậm và nghiêng***`
`___Từ cần in đậm và nghiêng___`
Kết quả:
***Từ cần in đậm và nghiêng***
___Từ cần in đậm và nghiêng___
## 2.3 Chèn link và image
### 2.3.1 Chèn link
Dùng `[]()` để chèn link, nội dung trong [] sẽ là thẻ text, nội dung trong () là link muốn chèn
VD: `[Github](https://github.com/)`
Kết quả: [Github](https://github.com/)
### 2.3.2 Chèn image
Dùng `![]()` để chèn ảnh, nội dung trong [] sẽ là thẻ text, nội dung trong () sẽ là địa chỉ ảnh muốn chèn
VD: `![Github](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR5CX9n3lqqPt-HruUD-idKOgAWAkYP4MPj7rjG3uWoRQ&s)`
Kết quả:
![Github](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR5CX9n3lqqPt-HruUD-idKOgAWAkYP4MPj7rjG3uWoRQ&s)

## 2.4 Tạo bảng
Để tạo bảng dùng `table><tbody><tr><th><th>`, chỉ cần ngăn cách bởi dấu | và cách đầu bảng với thân bảng bằng :--- (số dấu - tùy ý)
VD:
```
| Cột 1 | Cột 2 | Cột 3 | Cột 4 |
| :--- | :--- | :--- | :--- |
| A | B | C | D |
| E | F | G | H |
| I | K | L | M |
```
Kết quả: 
| Cột 1 | Cột 2 | Cột 3 | Cột 4 |
| :--- | :--- | :--- | :--- |
| A | B | C | D |
| E | F | G | H |
| I | K | L | M |

## 2.5 Các khối
### 2.5.1 Trích dẫn
Thêm > vào trước mỗi dòng trích dẫn
VD: 
```
> Trích dẫn
```
Kết quả:
> Trích dẫn
### 2.5.2 Danh sách
Thêm số, dấu chấm (1.) trước nội dung (dùng tab để phân cấp)
VD:
```
1. Mục một
2. Mục hai
```
Kết quả:
1. Mục một
2. Mục hai

Thêm dấu * hoặc - hoặc + trước nội dung
VD:
```
* Mục một
* Mục hai
```
Kết quả
* Mục một
* Mục hai

## 2.6 Khối lệnh
Để thêm một đoạn `<code>`, dùng 3 dấu ``` ở trước và sau đoạn đó, hoặc có thể dùng một dấu ` nếu chỉ có 1 dòng code
```
print("hello world")
```
### 2.7 Checkbox
Thêm cặp ngoặc vuông [], [x] 
VD: 
```
- [ ] Checkbox
- [x] Checked
```
Kết quả:
- [ ] Checkbox
- [x] Checked


