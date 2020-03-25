# Welcome to the bookmarketAPI wiki!

## Info
Bu bookmarket uchun tayyorlangan api. Hamma apida www.domain.uz tashlab ketiladi. Eng birinchi avrorizatsiyadan o'tqazish kerak device ni. So'ng sistema sizga <b>token<b> beradi qolgan so'rovlar shu token orqali amalga oshiriladi (agar token bermasangiz sistema 403 javob qaytaradi). 

## Public params all request
<table>
<tr>
<td valign="top"><b>lang</b></td>
<td>(<i>string</i>) <strong>ru, uz, en</strong>  -  Agar noto'g'ri yoki berilmasa sistemadagi default til bo'yicha  qaytaradi</td>
</tr>
<tr>
<td valign="top"><b>page</b></td>
<td>(<i>int</i>) <b>default: 0</b>  -  Agar qaytarilyapkan javob list ko'rinishida bo'ladigan bo'lsa bu sahifani boshlanishi hisoblanadi default: <b> 0</b> dan boshlanadi</td>
</tr>
<tr>
<td valign="top"><b>limit</b></td>
<td>(<i>int</i>) <b>default: 15</b>  -  Agar qaytarilyapkan javob list ko'rinishida bo'ladigan bo'lsa, shu sahifa uchun nechta qaytarishini anglatadi</td>
</tr>
</table>


## Methods
### Device Authentication
* [[/api/v1/device/register]] - Device ni to'yhatdan o'tqazish
* [[/api/v1/device/check]] - Ro'yhatdan o'tgan device ni tekshirish

### Languages
* [[/api/v1/device/languages]] - Sistemadagi tillar yo'yhatini olish

### Home
* [[/api/v1/home/store]] - Store sohifasini olish

### Category
* [[/api/v1/category/category_list]] - Kategoriyalarni ro'yhatini olsih

### Product
* [[/api/v1/product/product_list]] - Produktlar ro'yhatini olish
* [[/api/v1/product/product_info]] - Ma'lum produkt bo'yicha malumot olish

### Author
* [[/api/v1/author/author_list]] - Authorlar ro'yhatini olish
* [[/api/v1/author/author_info]] - Ma'lum author bo'yicha malumot olish
