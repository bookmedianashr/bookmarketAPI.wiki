## Description
Eng avval shu request orqali **token** olinadi va shu token orqali bez avtorizatsiyasiz ishlatish mumkin bo'lgan hamma oynalar (api) da shu **token** ishlatish kerak bo'ladi

## Resource URL
https://domain.uz/api/v1/device/register

## Method: POST

## Request params
<table>
<tr>
<td valign="top"><b>name</b></td>
<td>(<i>string</i>)  -  App nomi</td>
</tr>
<tr>
<td valign="top"><b>model</b></td>
<td>(<i>string</i>)  -  App model</td>
</tr>
<tr>
<td valign="top"><b>type</b></td>
<td>(<i>string</i>) <b>enam: I, A, D</b>  -  I - ios, A-android, D-desktop</td>
</tr>
<tr>
<td valign="top"><b>app_version</b></td>
<td>(<i>string</i>)  -  App version</td>
</tr>
<td valign="top"><b>os_version</b></td>
<td>(<i>string</i>)  -  App sistema versiyasi</td>
</tr>
<tr>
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
