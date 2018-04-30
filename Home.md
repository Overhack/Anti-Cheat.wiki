# OVERHACK ANTI-CHEAT API WIKI
Welcome to the official GitHub repository for the **Overhack Anti-Cheat API**. **Overhack Project** is a free competitive platform, with a dedicated Anti-Cheat, for the first time as a server-side application.
If you want to know more about **Overhack Project** please [click here](https://www.overhack.cloud).

<div align="center">
   <table align="center"><tbody>
      <tr>
         <td>Developed by <strong>Marco Cusano</strong></td>
         <td>v2.0</td>
      </tr>
      <tr>
         <td colspan="2"><a href="https://www.overhack.cloud">https://www.overhack.cloud</a></td>
      </tr>
   </tbody></table>
</div>

## Introduction
Create your own Anti-Cheat Client, thanks to the **Overhack Anti-Cheat API**.
Working using **POST** methods only, based on **v2.0 Overhack API** as following: `https://www.overhack.cloud/api/2.0/`. 

## Functions
Please consider to use your **POST** method calling `base` *(as specified above)* + `file.php` as following:

### Login
Use `/account.php`

PARAM|TYPE|DESCRIPTION|REQUIRED
---|---|---|---
task|string|The `task` value is the **action** you are going to perform|<div align="center"><img src="https://image.flaticon.com/icons/svg/390/390973.svg" width="16" height="16" /></div>
username|string|Overhack account Username or Email|<div align="center"><img src="https://image.flaticon.com/icons/svg/390/390973.svg" width="16" height="16" /></div>
password|string|Overhack account Password|<div align="center"><img src="https://image.flaticon.com/icons/svg/390/390973.svg" width="16" height="16" /></div>

**Example usage (HTML)**
```HTML
<form method="POST" action="https://www.overhack.cloud/api/2.0/account.php">
  <input name="username" type="text" required>
  <input name="password" type="password" required>
  <input name="task" type="text" value="login" class="hide hidden" required>
  <button type="submit">Perform Login</button> 
</form>
```