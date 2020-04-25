# API Documentation

## Info
Bu bookmarket uchun tayyorlangan api. Hamma apida www.domain.uz tashlab ketiladi. Eng birinchi avrorizatsiyadan o'tqazish kerak device ni. So'ng sistema sizga <b>token</b> beradi qolgan so'rovlar shu <b>token</b> orqali amalga oshiriladi (agar token bermasangiz sistema 403 javob qaytaradi). 

## Public All Request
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

## Public All Response
### Hamma response bir xil strukturada bo'ladi
<table>
<tr>
<td valign="top"><b>success</b></td>
<td>(<i>boolean</i>) -  Agar muofaqiyatli bo'lsa <b>true</b> qaytadi, aks holda <b>false</b> qaytadi</td>
</tr>
<tr>
<td valign="top"><b>data</b></td>
<td>(<i>array</i>) -  Hamma javoblar shu <b>data</b> ichida keladi, Agar response muofaqiyatsiz bo'ladigan bo'lsa yoki <b>ma'lumot yo'q</b> bo'lsa u holda <b>[]</b> bo'sh array qaytadi va <b>data</b>ni ichida <b>error</b> degan obyekt keladi va u <i>string</i> bo'ladi</td>
</tr>
<tr>
<td valign="top"><b>message</b></td>
<td>(<i>string</i>)  -  Response muofaqiyatli yoki yo'qligini bildirish uchun umumiy habar</td>
</tr>
</table>


## Methods
### Device Authentication
* [[/api/v1/device/register]] - Device ni to'yhatdan o'tqazish yoki o'zgartirish
* [[/api/v1/device/check]] - Ro'yhatdan o'tgan device ni tekshirish
* [[/api/v1/device/delete]] - Ne aktive qilish uchun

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

### User Authentication
* [[/api/v1/auth]] - firebase dan ro'yhatdan o'tgan userni, serverga ham saqlab qo'yish

### Wishlist
* [[/api/v1/wishlist]] - wishlist ro'yhati
* [[/api/v1/wishlist/add]] - wishlist ga qo'shish
* [[/api/v1/wishlist/delete]] - wishlist dan o'chirish


### Comment
* [[/api/v1/comment/list]] - bironta object ni ichidagi birinchi list commentni olish (hozirda: P-Product, C-Category, A-Author larga komment qoldirsa bo'ladi)
* [[/api/v1/comment/replies]] - Listdagi comment larga reply yozilgan bo'lsa shu ro'yxatni olish
* [[/api/v1/comment/add]] - comment qo'shish
* [[/api/v1/comment/delete]] - comment ni o'chirish, agar reply yozilmagan bo'lsa DB dan o'chib ketadi, agar bironta bo'lsa ham aktiv comment yozilgan bo'lsa text ni o'zi o'chadi
