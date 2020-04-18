## Description
Firebase orqali auth dna o'tgandan so'ng, **UID** beradi. shu **UID** ni olgandan so'ng accedd token olish uchun serverdan, zapros jo'natiladi

## Resource URL
https://domain.uz/api/v1/auth

## Method: POST

## Request params
<table>
<tr>
<td valign="top"><b>token</b></td>
<td>(<i>string</i>)  -  (Deiveni) Ro'yhatdan o'zganda berilgan <b>token</b></td>
</tr>
<td valign="top"><b>uid</b></td>
<td>(<i>string</i>)  -  Firebase dan olingan unique ID </td>
</tr>
</table>

## Response: data
<table>
<tr>
<td valign="top"><b>uid</b></td>
<td>(<i>string</i>)  -  unique token</td>
</tr>
<tr>
<td valign="top"><b>user_id</b></td>
<td>(<i>string</i>)  -  Userni saqlangandan keyingi user ID</td>
</tr>

<tr>
<td valign="top"><b>access_token</b></td>
<td>(<i>string</i>)  -  Auth dan o'tgalinini tasdiqlash uchun, token, qolgan request lar shu orqali ishlaydi</td>
</tr>
</table>
