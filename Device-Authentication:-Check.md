## Description
Device ni ro'yhatdan o'tgan yoki o'tmaganini aniqlash uchun. Agar device **status** active bo'lsa va berilgan qiaymatlar topilsa request muofaqiyatli qaytadi

## Resource URL
https://domain.uz/api/v1/device/check

## Method: POST

## Request params
<table>
<tr>
<td valign="top"><b>token</b></td>
<td>(<i>string</i>)  -  Ro'yhatdan o'zganda berilgan <b>token</b></td>
</tr>
<td valign="top"><b>uuid</b></td>
<td>(<i>string</i>)  -  Appni unique ID si </td>
</tr>
</table>

## Response: data
<table>
<tr>
<td valign="top"><b>token</b></td>
<td>(<i>string</i>)  -  unique token</td>
</tr>
<tr>
<td valign="top"><b>name</b></td>
<td>(<i>string</i>)  -  tasdiqlash ma'nosida nomi qaytarilyapti</td>
</tr>
</table>
