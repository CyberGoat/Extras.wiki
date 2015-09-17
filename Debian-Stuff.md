#DEBIAN Stuffs  

##dpkg command cheat sheet:  
_LINK: http://www.cyberciti.biz/howto/question/linux/dpkg-cheat-sheet.php_  
<table>
<td><b>Syntax <td><b>Description <td><b>Example  <tr>
<td>dpkg -i {.deb package} <td>Install the package <td>dpkg -i zip_2.31-3_i386.deb  <tr>
<td>dpkg -i {.deb package} <td>Upgrade package if it is installed else install a fresh copy of package <td>dpkg -i zip_2.31-3_i386.deb  <tr>
<td>dpkg -R {Directory-name} <td>Install all packages recursively from directory <td>dpkg -R /tmp/downloads  <tr>
<td>dpkg -r {package} <td>Remove/Delete an installed package except configuration files <td>dpkg -r zip  <tr>
<td>dpkg -P {package} <td>Remove/Delete everything including configuration files <td>dpkg -P apache-perl  <tr>
<td>dpkg -l <td>List all installed packages, along with package version and short description <td>dpkg -l  <br>
dokg -l | less  <br>
dpkg -l '*apache*'  <br>
dpkg -l | grep -i 'sudo'  <tr>
<td>dpkg -l {package} <td>List individual installed packages, along with package version and short description <td>dpkg -l apache-perl  <tr>
<td>dpkg -L {package} <td>Find out files are provided by the installed package i.e. list where files were installed <td>dpkg -L apache-perl  <br>
dpkg -L perl  <tr>
<td>dpkg -c {.Deb package} <td>List files provided (or owned) by the package i.e. List all files inside debian .deb package file, very useful to find where files would be installed <td>dpkg -c dc_1.06-19_i386.deb  <tr>
<td>dpkg -S {/path/to/file} <td>Find what package owns the file i.e. find out what package does file belong <td>dpkg -S /bin/netstat  <br>
dpkg -S /sbin/ippool  <tr>
<td>dpkg -p {package} <td>Display details about package package group, version, maintainer, Architecture, display depends packages, description etc <td>dpkg -p lsof  <tr>
<td>dpkg -s {package} | grep Status <td>Find out if Debian package is installed or not (status) <td>dpkg -s lsof | grep Status  <tr>
</table>
