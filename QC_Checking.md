<!DOCTYPE html><html><head></head><body>
<h3>CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0</h3>
<span>

<h4>Windows Base</h4>
<ol><li>Set Registry Key "HKLM\System\CurrentControlSet\Control\SAM:RelaxMinimumPasswordLengthLimits" to 1 [allows complex local passwords (14+)]</li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li></ol>
<h4>Group Policy</h4>
<ol><li>Passwords must not be reused until a total of 24 unique passwords have been used.</li>
<li>Maximum password age must be set not more than a year and not less than a day.</li>
<li>Minimum password length must be 14 or more characters.</li>
<li>Confirm "Password must meet complexity requirements" is enabled
<br>--- Can contain no more than two consecutive characters from the user account / full name.
<br>--- Be Six characters in length [Minimum].
<br>--- Must contain UpperCase, Lowercase, Base 10, and non-alphanumeric characters. In some cases unicode.
</li>
<li>Set "Store Passwords using reversible encryption" to disabled</li>
<li>Confirm "Account lockout duration" is set to 15 or more minutes</li>
<li>Set Account lockout threshold to 5 or less</li>
<li>Set "Allow Administrator account lockout" to enabled</li>
<li>Set "Reset account lockout counter after" between 15-30</li>
<li>Ensure "Access Credential Manager as a trusted caller" is set to 'no one'</li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li></ol>
</span>


</body></html>