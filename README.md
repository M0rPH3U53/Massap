# ![Massap](https://github.com/user-attachments/assets/ee9c7993-f1b7-4745-b7e3-e3ab187500e1)


Combinaisons de 2 outils de scanners de port

| Outils | URLs |
| --- | --- |
| <span style="color: #dddddd;">👁️</span> Nmap | https://nmap.org |
| <span style="color: #dddddd;">🔥</span> Masscan | https://github.com/robertdavidgraham/masscan |

## 🚀 Installation

```
┌─[m0rph3u5@parrot]─[~]
└──╼ $ sudo apt install masscan nmap xsltproc fonts-noto-color-emoji
```
## ⚠️ Config reseau
A modifier selon vos parametre reseau (dans le script)

```
# Config Reseau
gateway='192.168.56.1'
mac='0a:00:27:00:00:00'
```

## 👁️ Demo

https://github.com/user-attachments/assets/e38cab33-d284-4067-95c5-b75f14bccd1c

## 👁️ Demo
[192.168.56.253-tcp.html](https://github.com/user-attachments/files/36922658/192.168.56.253-tcp.html)
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html xmlns:fo="http://www.w3.org/1999/XSL/Format">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<!--generated with nmap.xsl - version 0.9c by Benjamin Erb - http://www.benjamin-erb.de/nmap_xsl.php --><style type="text/css">
/* stylesheet print */
@media print
{
  #menu {
    display:none;
  }

  body {
    font-family: Verdana, Helvetica, sans-serif;
  }
  
  h1 {
    font-size: 13pt;
    font-weight:bold;
    margin:4pt 0pt 0pt 0pt;
    padding:0;
  }

  h2 {
    font-size: 12pt;
    font-weight:bold;
    margin:3pt 0pt 0pt 0pt;
    padding:0;
  }

  h3, a:link, a:visited {
    font-size: 9pt;
    font-weight:bold;
    margin:1pt 0pt 0pt 20pt;
    padding:0;
    text-decoration: none;
    color: #000000;
  }

  p,ul {
    font-size: 9pt;
    margin:1pt 0pt 8pt 40pt;
    padding:0;
    text-align:left;
  }

  li {
    font-size: 9pt;
    margin:0;
    padding:0;
    text-align:left;
  }

  table {
    margin:1pt 0pt 8pt 40pt;
    border:0px;
    width:90%
  }

  td {
    border:0px;
    border-top:1px solid black;
    font-size: 9pt;
  }

  .head td {
    border:0px;
    font-weight:bold;
    font-size: 9pt;
  }
  .noprint { display: none; }
}

/* stylesheet screen */
@media screen
{
  body {
    font-family: Verdana, Helvetica, sans-serif;
    margin: 0px;
    background-color: #FFFFFF;
    color: #000000;
    text-align: center;
  }

  #container {
    text-align:left;
    margin: 10px auto;
    width: 90%;
  }

  h1 {
    font-family: Verdana, Helvetica, sans-serif;
    font-weight:bold;
    font-size: 14pt;
    color: #FFFFFF;
    background-color:#2A0D45;
    margin:10px 0px 0px 0px;
    padding:5px 4px 5px 4px;
    width: 100%;
    border:1px solid black;
    text-align: left;
  }

  h2 {
    font-family: Verdana, Helvetica, sans-serif;
    font-weight:bold;
    font-size: 11pt;
    color: #000000;
    margin:30px 0px 0px 0px;
    padding:4px;
    width: 100%;
    background-color:#F0F8FF;
    text-align: left;
  }

  h2.green {
    color: #000000;
    background-color:#CCFFCC;
    border-color:#006400;
  }

  h2.red {
    color: #000000;
    background-color:#FFCCCC;
    border-color:#8B0000;
  }
   
  h3 {
    font-family: Verdana, Helvetica, sans-serif;
    font-weight:bold;
    font-size: 10pt;
    color:#000000;
    background-color: #FFFFFF;
    width: 75%;
    text-align: left;
  }

  p {
    font-family: Verdana, Helvetica, sans-serif;
    font-size: 8pt;
    color:#000000;
    background-color: #FFFFFF;
    width: 75%;
    text-align: left;
  }

  p i {
    font-family: Verdana, Helvetica, sans-serif;
    font-size: 8pt;
    color:#000000;
    background-color: #CCCCCC;
  }

  ul {
    font-family: Verdana, Helvetica, sans-serif;
    font-size: 8pt;
    color:#000000;
    background-color: #FFFFFF;
    width: 75%;
    text-align: left;
  }

  a {
    font-family: Verdana, Helvetica, sans-serif;
    text-decoration: none;
    font-size: 8pt;
    color:#000000;
    font-weight:bold;
    background-color: #FFFFFF;
    color: #000000;
  }

  li a {
    font-family: Verdana, Helvetica, sans-serif;
    text-decoration: none;
    font-size: 10pt;
    color:#000000;
    font-weight:bold;
    background-color: #FFFFFF;
    color: #000000;
  }

  a:hover {
    text-decoration: underline;
  }

  a.up {
      color:#006400;
  }

  table {
    width: 80%;
    border:0px;
    color: #000000;
    background-color: #000000;
    margin:10px;
  }

  tr {
    vertical-align:top;
    font-family: Verdana, Helvetica, sans-serif;
    font-size: 8pt;
    color:#000000;
    background-color: #FFFFFF;
  }

  tr.head {
    background-color: #E1E1E1;
    color: #000000;
    font-weight:bold;
  }

  tr.open {
    background-color: #CCFFCC;
    color: #000000;
  }
	
  tr.script {
    background-color: #EFFFF7;
    color: #000000;
  }

  tr.filtered {
    background-color: #F2F2F2;
    color: #000000;
  }

  tr.closed {
    background-color: #F2F2F2;
    color: #000000;
  }
    
  td {
    padding:2px;
  }
        
  #menu li {
    display         : inline;
    margin          : 0;
    /*margin-right    : 10px;*/
    padding         : 0;
    list-style-type : none;
  }    
 
  #menubox {
    position: fixed;
    bottom: 0px;
    right: 0px;
    width: 120px;
  }
  
  
  
  /* This section handle's IE's refusal to honor the fixed CSS attribute */
  
  * html div#menubox {
    position: absolute;
    top:expression(eval(
      document.compatMode && document.compatMode=='CSS1Compat') ?
      documentElement.scrollTop+(documentElement.clientHeight-this.clientHeight) 
      : document.body.scrollTop +(document.body.clientHeight-this.clientHeight));
  }
  /* This fixes the jerky effect when scrolling in IE*/
  * html,* html body {
    background: #fff url(nosuchfile) fixed;
  }

  
 
  .up {
    color: #000000;
    background-color:#CCFFCC;
  }
  
  .down {
    color:#626262;
    background-color: #F2F2F2;
  }

  .print_only { display: none; }
  .hidden { display: none; }
  .unhidden { display: block; }
  
}
</style>
<title>Nmap Scan Report - Scanned at Sun Dec 27 19:10:31 2026</title>
<script type="text/javascript">
     
      
                
      function toggle(divID) {
        var item = document.getElementById(divID);
        if (item) {
          item.className=(item.className=='hidden')?'unhidden':'hidden';
        }
      }
           
      function togglePorts(tableID,portState) {
        var table = document.getElementById(tableID);    
        var tbody = table.getElementsByTagName("tbody")[0];
        var rows = tbody.getElementsByTagName("tr");
        for (var i=0; i < rows.length; i++) {
          var value = rows[i].getElementsByTagName("td")[2].firstChild.nodeValue;
          if (value == portState) {
            rows[i].style.display = (rows[i].style.display == 'none')?'':'none';
          }
        }
      }
      
      function toggleAll(portState) {
        var allTables = document.getElementsByTagName("table");
        for (var c=0; c < allTables.length; c++) {
          if (allTables[c].id != "") {
            togglePorts(allTables[c].id, portState)
          }
        }
      }
      
      function init (){
        toggleAll('closed');
        toggleAll('filtered');     
      }     
            
      window.onload = init; 
      
      
    
    </script>
</head>
<body>
<a name="top"></a><div id="container">
<h1>Nmap Scan Report - Scanned at Sun Dec 27 19:10:31 2026</h1>
<ul id="menu">
<li><a href="#scansummary">Scan Summary</a></li>
<li> | <a href="#host_192_168_56_253" class="up">192.168.56.253</a>
</li>
</ul>
<a name="scansummary"></a><hr class="print_only">
<h2>Scan Summary</h2>
<p>
      Nmap 7.95 was initiated at Sun Dec 27 19:10:31 2026 with these arguments:<br><i>nmap -sS -A -p 8080,445,3306,22,21,80,631,3500,6697 --script vuln -v -oX /home/m0rph3u5/Massap/192.168.56.253-tcp.xml 192.168.56.253</i><br></p>
<p>
    Verbosity: 1; Debug level 0</p>
<p>Nmap done at Sun Dec 27 19:16:50 2026; 1 IP address (1 host up) scanned in 378.74 seconds</p>
<hr class="print_only">
<a name="host_192_168_56_253"></a><h2 class="up">192.168.56.253<span class="print_only">(online)</span>
</h2>
<div id="hostblock_192.168.56.253" class="unhidden">
<h3>Address</h3>
<ul>
<li>192.168.56.253
            (ipv4)
          </li>
<li>08:00:27:2B:77:1C - PCS Systemtechnik/Oracle VirtualBox virtual NIC 
            (mac)
          </li>
</ul>



<h3>Ports</h3>
<table id="porttable_192.168.56.253" cellspacing="1">
<tr class="head">
<td colspan="2">Port</td>
<td>State 
          <a href="javascript:togglePorts('porttable_192.168.56.253','closed');"><span class="noprint"><small> (toggle closed [0] </small></span></a><a href="javascript:togglePorts('porttable_192.168.56.253','filtered');"><span class="noprint"><small> | filtered [0])</small></span></a>
</td>
<td>Service</td>
<td>Reason</td>
<td>Product</td>
<td>Version</td>
<td>Extra info</td>
</tr>
<tr class="open">
<td>21</td>
<td>tcp</td>
<td>open</td>
<td>ftp </td>
<td>syn-ack</td>
<td>ProFTPD </td>
<td>1.3.5 </td>
<td> </td>
</tr>
<tr class="script">
<td></td>
<td>vulners </td>
<td colspan="6"><pre>
  cpe:/a:proftpd:proftpd:1.3.5: 
    	SSV:89326	10.0	https://vulners.com/seebug/SSV:89326	*EXPLOIT*
    	SAINT:FD1752E124A72FD3A26EEB9B315E8382	10.0	https://vulners.com/saint/SAINT:FD1752E124A72FD3A26EEB9B315E8382	*EXPLOIT*
    	SAINT:950EB68D408A40399926A4CCAD3CC62E	10.0	https://vulners.com/saint/SAINT:950EB68D408A40399926A4CCAD3CC62E	*EXPLOIT*
    	SAINT:63FB77B9136D48259E4F0D4CDA35E957	10.0	https://vulners.com/saint/SAINT:63FB77B9136D48259E4F0D4CDA35E957	*EXPLOIT*
    	SAINT:1B08F4664C428B180EEC9617B41D9A2C	10.0	https://vulners.com/saint/SAINT:1B08F4664C428B180EEC9617B41D9A2C	*EXPLOIT*
    	PROFTPD_MOD_COPY	10.0	https://vulners.com/canvas/PROFTPD_MOD_COPY	*EXPLOIT*
    	PACKETSTORM:162777	10.0	https://vulners.com/packetstorm/PACKETSTORM:162777	*EXPLOIT*
    	PACKETSTORM:132218	10.0	https://vulners.com/packetstorm/PACKETSTORM:132218	*EXPLOIT*
    	PACKETSTORM:131567	10.0	https://vulners.com/packetstorm/PACKETSTORM:131567	*EXPLOIT*
    	PACKETSTORM:131555	10.0	https://vulners.com/packetstorm/PACKETSTORM:131555	*EXPLOIT*
    	PACKETSTORM:131505	10.0	https://vulners.com/packetstorm/PACKETSTORM:131505	*EXPLOIT*
    	MSF:EXPLOIT-UNIX-FTP-PROFTPD_MODCOPY_EXEC-	10.0	https://vulners.com/metasploit/MSF:EXPLOIT-UNIX-FTP-PROFTPD_MODCOPY_EXEC-	*EXPLOIT*
    	KS:SCANNER-TCP-CVE_2015_3306_DETECT	10.0	https://vulners.com/kittysploit/KS:SCANNER-TCP-CVE_2015_3306_DETECT	*EXPLOIT*
    	EDB-ID:49908	10.0	https://vulners.com/exploitdb/EDB-ID:49908	*EXPLOIT*
    	EDB-ID:37262	10.0	https://vulners.com/exploitdb/EDB-ID:37262	*EXPLOIT*
    	EDB-ID:36803	10.0	https://vulners.com/exploitdb/EDB-ID:36803	*EXPLOIT*
    	EDB-ID:36742	10.0	https://vulners.com/exploitdb/EDB-ID:36742	*EXPLOIT*
    	D5929A9C-0BAE-5BF5-9D2D-8E59DD6AC615	10.0	https://vulners.com/githubexploit/D5929A9C-0BAE-5BF5-9D2D-8E59DD6AC615	*EXPLOIT*
    	CVE-2015-3306	10.0	https://vulners.com/cve/CVE-2015-3306
    	BC7F9971-F233-5C1A-AA5E-DAA7587C7DED	10.0	https://vulners.com/githubexploit/BC7F9971-F233-5C1A-AA5E-DAA7587C7DED	*EXPLOIT*
    	B6F92091-7EBE-5E40-8BC1-2658A4603050	10.0	https://vulners.com/githubexploit/B6F92091-7EBE-5E40-8BC1-2658A4603050	*EXPLOIT*
    	9447BC14-2E61-5AA6-A5B1-EA4BF81746FF	10.0	https://vulners.com/githubexploit/9447BC14-2E61-5AA6-A5B1-EA4BF81746FF	*EXPLOIT*
    	2D33D81A-E898-5537-AD2E-9F2BC986C1A4	10.0	https://vulners.com/githubexploit/2D33D81A-E898-5537-AD2E-9F2BC986C1A4	*EXPLOIT*
    	27D143DE-8696-5640-9005-C17ACF01DD9C	10.0	https://vulners.com/githubexploit/27D143DE-8696-5640-9005-C17ACF01DD9C	*EXPLOIT*
    	1EEE27D9-DFF4-517B-9EAB-CCDECA6EF254	10.0	https://vulners.com/githubexploit/1EEE27D9-DFF4-517B-9EAB-CCDECA6EF254	*EXPLOIT*
    	1337DAY-ID-36298	10.0	https://vulners.com/zdt/1337DAY-ID-36298	*EXPLOIT*
    	1337DAY-ID-23720	10.0	https://vulners.com/zdt/1337DAY-ID-23720	*EXPLOIT*
    	1337DAY-ID-23544	10.0	https://vulners.com/zdt/1337DAY-ID-23544	*EXPLOIT*
    	0D531276-4E46-5C77-95C9-278B5AD82984	10.0	https://vulners.com/githubexploit/0D531276-4E46-5C77-95C9-278B5AD82984	*EXPLOIT*
    	MEND:CVE-2026-42167	9.2	https://vulners.com/mend/MEND:CVE-2026-42167
    	MEND:CVE-2026-63090	8.8	https://vulners.com/mend/MEND:CVE-2026-63090
    	CVE-2026-63090	8.8	https://vulners.com/cve/CVE-2026-63090
    	CVE-2026-35025	8.6	https://vulners.com/cve/CVE-2026-35025
    	MEND:CVE-2026-143862	8.3	https://vulners.com/mend/MEND:CVE-2026-143862
    	PACKETSTORM:229967	8.1	https://vulners.com/packetstorm/PACKETSTORM:229967	*EXPLOIT*
    	KS:POST-FTP-EXPLOITS-PROFTPD_MOD_SQL_CVE_2026_42167_STOR_RCE	8.1	https://vulners.com/kittysploit/KS:POST-FTP-EXPLOITS-PROFTPD_MOD_SQL_CVE_2026_42167_STOR_RCE	*EXPLOIT*
    	KS:EXPLOITS-LINUX-FTP-PROFTPD_MOD_SQL_CVE_2026_42167_RCE	8.1	https://vulners.com/kittysploit/KS:EXPLOITS-LINUX-FTP-PROFTPD_MOD_SQL_CVE_2026_42167_RCE	*EXPLOIT*
    	EE17E53E-C92B-5F91-BF4B-9E9511471132	8.1	https://vulners.com/githubexploit/EE17E53E-C92B-5F91-BF4B-9E9511471132	*EXPLOIT*
    	EDCFB5A3-3CC8-5AE9-A02F-CEC5BAD53863	8.1	https://vulners.com/githubexploit/EDCFB5A3-3CC8-5AE9-A02F-CEC5BAD53863	*EXPLOIT*
    	EDB-ID:52658	8.1	https://vulners.com/exploitdb/EDB-ID:52658	*EXPLOIT*
    	CVE-2026-44331	8.1	https://vulners.com/cve/CVE-2026-44331
    	CVE-2026-42167	8.1	https://vulners.com/cve/CVE-2026-42167
    	CB4E4765-38DF-5BC4-AD88-3DC5E99F329F	8.1	https://vulners.com/githubexploit/CB4E4765-38DF-5BC4-AD88-3DC5E99F329F	*EXPLOIT*
    	6AA60140-B0EA-5986-806E-3FC4CD991555	8.1	https://vulners.com/githubexploit/6AA60140-B0EA-5986-806E-3FC4CD991555	*EXPLOIT*
    	3522B931-4FE8-5250-93B7-465D616321B4	8.1	https://vulners.com/githubexploit/3522B931-4FE8-5250-93B7-465D616321B4	*EXPLOIT*
    	CVE-2026-53994	7.7	https://vulners.com/cve/CVE-2026-53994
    	CVE-2026-145552	7.6	https://vulners.com/cve/CVE-2026-145552
    	CVE-2026-159552	7.5	https://vulners.com/cve/CVE-2026-159552
    	CVE-2024-48651	7.5	https://vulners.com/cve/CVE-2024-48651
    	CVE-2023-51713	7.5	https://vulners.com/cve/CVE-2023-51713
    	CVE-2021-46854	7.5	https://vulners.com/cve/CVE-2021-46854
    	CVE-2020-9272	7.5	https://vulners.com/cve/CVE-2020-9272
    	CVE-2019-19272	7.5	https://vulners.com/cve/CVE-2019-19272
    	CVE-2019-19271	7.5	https://vulners.com/cve/CVE-2019-19271
    	CVE-2019-19270	7.5	https://vulners.com/cve/CVE-2019-19270
    	CVE-2019-18217	7.5	https://vulners.com/cve/CVE-2019-18217
    	CVE-2016-3125	7.5	https://vulners.com/cve/CVE-2016-3125
    	CNVD-2020-14677	7.5	https://vulners.com/cnvd/CNVD-2020-14677
    	CNVD-2019-44557	7.5	https://vulners.com/cnvd/CNVD-2019-44557
    	MEND:CVE-2026-63091	7.1	https://vulners.com/mend/MEND:CVE-2026-63091
    	CVE-2026-63091	7.1	https://vulners.com/cve/CVE-2026-63091
    	MEND:CVE-2026-156314	6.9	https://vulners.com/mend/MEND:CVE-2026-156314
    	CVE-2026-156314	6.9	https://vulners.com/cve/CVE-2026-156314
    	CVE-2026-156312	6.9	https://vulners.com/cve/CVE-2026-156312
    	CVE-2026-119146	6.3	https://vulners.com/cve/CVE-2026-119146
    	CVE-2026-119364	6.0	https://vulners.com/cve/CVE-2026-119364
    	FD2E0EBA-ED84-5304-8862-84BCDEB2F288	5.9	https://vulners.com/githubexploit/FD2E0EBA-ED84-5304-8862-84BCDEB2F288	*EXPLOIT*
    	CVE-2023-48795	5.9	https://vulners.com/cve/CVE-2023-48795
    	999F3EF8-6D45-5F10-A4C8-6185D82D4552	5.9	https://vulners.com/githubexploit/999F3EF8-6D45-5F10-A4C8-6185D82D4552	*EXPLOIT*
    	95701F45-FA5E-5035-90A2-A0183EF1CCA5	5.9	https://vulners.com/githubexploit/95701F45-FA5E-5035-90A2-A0183EF1CCA5	*EXPLOIT*
    	721F040C-37BC-59E1-9433-01A2EAC2E755	5.9	https://vulners.com/githubexploit/721F040C-37BC-59E1-9433-01A2EAC2E755	*EXPLOIT*
    	4DD56DFB-86AE-5262-A5E4-3AA55E050545	5.9	https://vulners.com/githubexploit/4DD56DFB-86AE-5262-A5E4-3AA55E050545	*EXPLOIT*
    	CVE-2017-7418	5.5	https://vulners.com/cve/CVE-2017-7418
    	CVE-2026-145554	5.3	https://vulners.com/cve/CVE-2026-145554
    	CVE-2026-119147	5.3	https://vulners.com/cve/CVE-2026-119147
    	CVE-2013-4359	5.0	https://vulners.com/cve/CVE-2013-4359
    	CVE-2026-159551	4.3	https://vulners.com/cve/CVE-2026-159551
    	CVE-2026-159550	4.3	https://vulners.com/cve/CVE-2026-159550
    	CVE-2026-145553	4.2	https://vulners.com/cve/CVE-2026-145553
    	CVE-2026-159549	3.1	https://vulners.com/cve/CVE-2026-159549
    	AA06DC52-7C1A-5600-AB1F-D2B5C8CD2EC8	0.0	https://vulners.com/githubexploit/AA06DC52-7C1A-5600-AB1F-D2B5C8CD2EC8	*EXPLOIT* </pre></td>
</tr>
<tr class="open">
<td>22</td>
<td>tcp</td>
<td>open</td>
<td>ssh </td>
<td>syn-ack</td>
<td>OpenSSH </td>
<td>6.6.1p1 Ubuntu 2ubuntu2.13 </td>
<td>Ubuntu Linux; protocol 2.0 </td>
</tr>
<tr class="script">
<td></td>
<td>vulners </td>
<td colspan="6"><pre>
  cpe:/a:openbsd:openssh:6.6.1p1: 
    	DF059135-2CF5-5441-8F22-E6EF1DEE5F6E	10.0	https://vulners.com/gitee/DF059135-2CF5-5441-8F22-E6EF1DEE5F6E	*EXPLOIT*
    	260BB20D-7E01-5A22-AD21-20F63E8EC7CE	10.0	https://vulners.com/githubexploit/260BB20D-7E01-5A22-AD21-20F63E8EC7CE	*EXPLOIT*
    	PACKETSTORM:173661	9.8	https://vulners.com/packetstorm/PACKETSTORM:173661	*EXPLOIT*
    	F0979183-AE88-53B4-86CF-3AF0523F3807	9.8	https://vulners.com/githubexploit/F0979183-AE88-53B4-86CF-3AF0523F3807	*EXPLOIT*
    	CVE-2023-38408	9.8	https://vulners.com/cve/CVE-2023-38408
    	CVE-2016-1908	9.8	https://vulners.com/cve/CVE-2016-1908
    	CEF8EC43-BFE2-5B5E-8918-54A90DA092B4	9.8	https://vulners.com/githubexploit/CEF8EC43-BFE2-5B5E-8918-54A90DA092B4	*EXPLOIT*
    	B8190CDB-3EB9-5631-9828-8064A1575B23	9.8	https://vulners.com/githubexploit/B8190CDB-3EB9-5631-9828-8064A1575B23	*EXPLOIT*
    	A2B36B85-C737-548F-8C04-9339EDCDBFF5	9.8	https://vulners.com/githubexploit/A2B36B85-C737-548F-8C04-9339EDCDBFF5	*EXPLOIT*
    	9D6C1179-343F-5F43-9E3E-825A965D4E41	9.8	https://vulners.com/githubexploit/9D6C1179-343F-5F43-9E3E-825A965D4E41	*EXPLOIT*
    	8FC9C5AB-3968-5F3C-825E-E8DB5379A623	9.8	https://vulners.com/githubexploit/8FC9C5AB-3968-5F3C-825E-E8DB5379A623	*EXPLOIT*
    	8AD01159-548E-546E-AA87-2DE89F3927EC	9.8	https://vulners.com/githubexploit/8AD01159-548E-546E-AA87-2DE89F3927EC	*EXPLOIT*
    	6BCCE8FA-BD26-5A5D-BDBF-E1CF6D96EAA3	9.8	https://vulners.com/githubexploit/6BCCE8FA-BD26-5A5D-BDBF-E1CF6D96EAA3	*EXPLOIT*
    	6192C35D-F78B-5C0A-AB8D-9826A79A5320	9.8	https://vulners.com/githubexploit/6192C35D-F78B-5C0A-AB8D-9826A79A5320	*EXPLOIT*
    	4ED5D293-F793-5580-8248-5C13E58A1C21	9.8	https://vulners.com/githubexploit/4ED5D293-F793-5580-8248-5C13E58A1C21	*EXPLOIT*
    	2227729D-6700-5C8F-8930-1EEAFD4B9FF0	9.8	https://vulners.com/githubexploit/2227729D-6700-5C8F-8930-1EEAFD4B9FF0	*EXPLOIT*
    	0221525F-07F5-5790-912D-F4B9E2D1B587	9.8	https://vulners.com/githubexploit/0221525F-07F5-5790-912D-F4B9E2D1B587	*EXPLOIT*
    	PACKETSTORM:244535	9.4	https://vulners.com/packetstorm/PACKETSTORM:244535	*EXPLOIT*
    	CVE-2026-60002	9.4	https://vulners.com/cve/CVE-2026-60002
    	9B79FBA3-FD5F-511A-A259-4168263DF661	9.4	https://vulners.com/githubexploit/9B79FBA3-FD5F-511A-A259-4168263DF661	*EXPLOIT*
    	8C1282C7-6C9E-554F-B11A-55F789291061	9.4	https://vulners.com/sploithound/8C1282C7-6C9E-554F-B11A-55F789291061	*EXPLOIT*
    	CVE-2015-5600	8.5	https://vulners.com/cve/CVE-2015-5600
    	CNVD-2015-05115	8.5	https://vulners.com/cnvd/CNVD-2015-05115
    	MSF:EXPLOIT-LINUX-SSH-OPENSSH_MUSL_CRYPT_BYPASS-	8.1	https://vulners.com/metasploit/MSF:EXPLOIT-LINUX-SSH-OPENSSH_MUSL_CRYPT_BYPASS-	*EXPLOIT*
    	KS:SCANNER-SSH-OPENSSH_CVE_2026_123158_DETECT	8.1	https://vulners.com/kittysploit/KS:SCANNER-SSH-OPENSSH_CVE_2026_123158_DETECT	*EXPLOIT*
    	KS:EXPLOITS-LINUX-SSH-OPENSSH_CVE_2026_123158_SSHHOLE	8.1	https://vulners.com/kittysploit/KS:EXPLOITS-LINUX-SSH-OPENSSH_CVE_2026_123158_SSHHOLE	*EXPLOIT*
    	F8FFD1C8-DD2C-55E6-B8FB-2EB17A8DACA5	8.1	https://vulners.com/sploithound/F8FFD1C8-DD2C-55E6-B8FB-2EB17A8DACA5	*EXPLOIT*
    	DEA9938D-A807-575B-9037-62DB2F014366	8.1	https://vulners.com/githubexploit/DEA9938D-A807-575B-9037-62DB2F014366	*EXPLOIT*
    	DDA6EF40-B8C9-5A97-BAFB-E163F39AA332	8.1	https://vulners.com/githubexploit/DDA6EF40-B8C9-5A97-BAFB-E163F39AA332	*EXPLOIT*
    	D65E3FF5-61C7-5E46-BC76-13421221FB23	8.1	https://vulners.com/githubexploit/D65E3FF5-61C7-5E46-BC76-13421221FB23	*EXPLOIT*
    	CVE-2026-35414	8.1	https://vulners.com/cve/CVE-2026-35414
    	CVE-2026-35386	8.1	https://vulners.com/cve/CVE-2026-35386
    	CVE-2026-35385	8.1	https://vulners.com/cve/CVE-2026-35385
    	CVE-2026-123158	8.1	https://vulners.com/cve/CVE-2026-123158
    	CE95A8E3-1ACC-5757-91C9-9B24D624F3BC	8.1	https://vulners.com/sploithound/CE95A8E3-1ACC-5757-91C9-9B24D624F3BC	*EXPLOIT*
    	C7BEBF2B-9C42-5FA8-80E1-3D371B3C964F	8.1	https://vulners.com/githubexploit/C7BEBF2B-9C42-5FA8-80E1-3D371B3C964F	*EXPLOIT*
    	C0D483B1-8E15-5E4B-BCCF-A69CAE6B07F2	8.1	https://vulners.com/githubexploit/C0D483B1-8E15-5E4B-BCCF-A69CAE6B07F2	*EXPLOIT*
    	BE833F9C-69B7-5632-B291-A9B34A4EEA93	8.1	https://vulners.com/githubexploit/BE833F9C-69B7-5632-B291-A9B34A4EEA93	*EXPLOIT*
    	BD6BCE9C-628A-5692-B6ED-917BA9E7D4E8	8.1	https://vulners.com/githubexploit/BD6BCE9C-628A-5692-B6ED-917BA9E7D4E8	*EXPLOIT*
    	BCF0A553-92B5-58C6-B289-3D7A57139E9D	8.1	https://vulners.com/sploithound/BCF0A553-92B5-58C6-B289-3D7A57139E9D	*EXPLOIT*
    	BA3887BD-F579-53B1-A4A4-FF49E953E1C0	8.1	https://vulners.com/githubexploit/BA3887BD-F579-53B1-A4A4-FF49E953E1C0	*EXPLOIT*
    	B3389CF1-F622-57BE-A586-70BF411281A9	8.1	https://vulners.com/githubexploit/B3389CF1-F622-57BE-A586-70BF411281A9	*EXPLOIT*
    	B168F601-4F15-5F19-B4D0-177B7B23B3E1	8.1	https://vulners.com/githubexploit/B168F601-4F15-5F19-B4D0-177B7B23B3E1	*EXPLOIT*
    	ACB7FA4A-ECAB-5AA1-86F6-55600C3EA28A	8.1	https://vulners.com/githubexploit/ACB7FA4A-ECAB-5AA1-86F6-55600C3EA28A	*EXPLOIT*
    	A9CF00EB-B384-5844-A9F0-E84AC7F3589C	8.1	https://vulners.com/githubexploit/A9CF00EB-B384-5844-A9F0-E84AC7F3589C	*EXPLOIT*
    	A8C26D3C-EB82-528C-AA0A-8B828D6975D8	8.1	https://vulners.com/githubexploit/A8C26D3C-EB82-528C-AA0A-8B828D6975D8	*EXPLOIT*
    	A4F677B0-22A3-51E0-92A2-72493F722250	8.1	https://vulners.com/githubexploit/A4F677B0-22A3-51E0-92A2-72493F722250	*EXPLOIT*
    	8F523736-AC22-5230-A9E4-AA894E15B9EF	8.1	https://vulners.com/sploithound/8F523736-AC22-5230-A9E4-AA894E15B9EF	*EXPLOIT*
    	872C3267-280A-5E33-967A-5A54B7C4417B	8.1	https://vulners.com/githubexploit/872C3267-280A-5E33-967A-5A54B7C4417B	*EXPLOIT*
    	866F6389-A244-5C05-B78E-F5F41ACDF24F	8.1	https://vulners.com/sploithound/866F6389-A244-5C05-B78E-F5F41ACDF24F	*EXPLOIT*
    	862A771E-3AF9-5036-B0CF-1256123760BD	8.1	https://vulners.com/githubexploit/862A771E-3AF9-5036-B0CF-1256123760BD	*EXPLOIT*
    	79D178C2-F8FE-5D7E-B082-111995D781DE	8.1	https://vulners.com/githubexploit/79D178C2-F8FE-5D7E-B082-111995D781DE	*EXPLOIT*
    	76825432-A307-5EA8-814A-2F0503A065CB	8.1	https://vulners.com/githubexploit/76825432-A307-5EA8-814A-2F0503A065CB	*EXPLOIT*
    	75006971-D0D1-57E8-A90C-C359FC3E451D	8.1	https://vulners.com/githubexploit/75006971-D0D1-57E8-A90C-C359FC3E451D	*EXPLOIT*
    	74ED054F-ACB8-5519-A1F4-7DA63E52D716	8.1	https://vulners.com/sploithound/74ED054F-ACB8-5519-A1F4-7DA63E52D716	*EXPLOIT*
    	6EB14C4C-2C3B-59F6-B306-71AD26EA264E	8.1	https://vulners.com/githubexploit/6EB14C4C-2C3B-59F6-B306-71AD26EA264E	*EXPLOIT*
    	670EA183-3BAE-5819-A237-BB07C8BCE43A	8.1	https://vulners.com/sploithound/670EA183-3BAE-5819-A237-BB07C8BCE43A	*EXPLOIT*
    	6500F430-B7C7-55F6-81B3-2C608C870BE4	8.1	https://vulners.com/githubexploit/6500F430-B7C7-55F6-81B3-2C608C870BE4	*EXPLOIT*
    	6306F278-56BD-5E52-89CC-A759602886BC	8.1	https://vulners.com/githubexploit/6306F278-56BD-5E52-89CC-A759602886BC	*EXPLOIT*
    	60E9BA48-CCDF-51EA-A785-598058F2A716	8.1	https://vulners.com/githubexploit/60E9BA48-CCDF-51EA-A785-598058F2A716	*EXPLOIT*
    	5BD3DADB-C399-5EBD-9F5D-B97B4E43BED3	8.1	https://vulners.com/githubexploit/5BD3DADB-C399-5EBD-9F5D-B97B4E43BED3	*EXPLOIT*
    	5882B152-99E5-5083-8C68-1A084F5B2978	8.1	https://vulners.com/githubexploit/5882B152-99E5-5083-8C68-1A084F5B2978	*EXPLOIT*
    	52C08341-D0DD-53F9-B903-8A2C5924FAE5	8.1	https://vulners.com/githubexploit/52C08341-D0DD-53F9-B903-8A2C5924FAE5	*EXPLOIT*
    	4FB01B00-F993-5CAF-BD57-D7E290D10C1F	8.1	https://vulners.com/githubexploit/4FB01B00-F993-5CAF-BD57-D7E290D10C1F	*EXPLOIT*
    	4F5FA7CB-4EDA-58D9-8D5B-C2F3E1DDC95A	8.1	https://vulners.com/githubexploit/4F5FA7CB-4EDA-58D9-8D5B-C2F3E1DDC95A	*EXPLOIT*
    	4893E340-2018-582E-B526-54B814736A43	8.1	https://vulners.com/githubexploit/4893E340-2018-582E-B526-54B814736A43	*EXPLOIT*
    	4786EC9A-75D9-5E56-9B80-D9AADC054FBF	8.1	https://vulners.com/githubexploit/4786EC9A-75D9-5E56-9B80-D9AADC054FBF	*EXPLOIT*
    	451A6E9F-423A-5AC6-9B90-82575D79B84C	8.1	https://vulners.com/githubexploit/451A6E9F-423A-5AC6-9B90-82575D79B84C	*EXPLOIT*
    	448F82C7-ABEB-5D95-9DCF-976089A71807	8.1	https://vulners.com/githubexploit/448F82C7-ABEB-5D95-9DCF-976089A71807	*EXPLOIT*
    	414DDD64-9396-5E39-87E7-BB68111AF347	8.1	https://vulners.com/githubexploit/414DDD64-9396-5E39-87E7-BB68111AF347	*EXPLOIT*
    	3D71AD6B-BED8-5525-9E73-753C33894A9F	8.1	https://vulners.com/githubexploit/3D71AD6B-BED8-5525-9E73-753C33894A9F	*EXPLOIT*
    	35D0368C-8440-59FE-8F9E-ED0F1C57D8A4	8.1	https://vulners.com/githubexploit/35D0368C-8440-59FE-8F9E-ED0F1C57D8A4	*EXPLOIT*
    	358B4923-5468-5A12-BE6A-D7E2483BECD9	8.1	https://vulners.com/githubexploit/358B4923-5468-5A12-BE6A-D7E2483BECD9	*EXPLOIT*
    	33EC583F-CD31-570F-BE24-2AA7619654BC	8.1	https://vulners.com/githubexploit/33EC583F-CD31-570F-BE24-2AA7619654BC	*EXPLOIT*
    	293CDBD4-6C46-5291-BF42-0F12BF7E8DCA	8.1	https://vulners.com/githubexploit/293CDBD4-6C46-5291-BF42-0F12BF7E8DCA	*EXPLOIT*
    	29254286-742E-59CE-B587-8AE1E8FF562A	8.1	https://vulners.com/sploithound/29254286-742E-59CE-B587-8AE1E8FF562A	*EXPLOIT*
    	2837778E-053C-5F5D-903F-50242A7709CE	8.1	https://vulners.com/githubexploit/2837778E-053C-5F5D-903F-50242A7709CE	*EXPLOIT*
    	271CAB54-7F5A-5F2D-8147-30E7B6F29C49	8.1	https://vulners.com/sploithound/271CAB54-7F5A-5F2D-8147-30E7B6F29C49	*EXPLOIT*
    	20292CE5-57D9-5262-BDD5-9432B615EC6E	8.1	https://vulners.com/githubexploit/20292CE5-57D9-5262-BDD5-9432B615EC6E	*EXPLOIT*
    	1DD8F2A9-D308-5E9F-9308-E66E2BB5192B	8.1	https://vulners.com/sploithound/1DD8F2A9-D308-5E9F-9308-E66E2BB5192B	*EXPLOIT*
    	1DD1FC40-E2F7-58A9-BEDD-896A88FC2C37	8.1	https://vulners.com/githubexploit/1DD1FC40-E2F7-58A9-BEDD-896A88FC2C37	*EXPLOIT*
    	1DAYEXPLOIT:CVE-2026-123158	8.1	https://vulners.com/1dayexploit/1DAYEXPLOIT:CVE-2026-123158	*EXPLOIT*
    	13D75AAD-71B7-5002-B568-916A55EFC964	8.1	https://vulners.com/sploithound/13D75AAD-71B7-5002-B568-916A55EFC964	*EXPLOIT*
    	0BFD1F09-9D43-5DC3-A7D8-C742A5A66C31	8.1	https://vulners.com/githubexploit/0BFD1F09-9D43-5DC3-A7D8-C742A5A66C31	*EXPLOIT*
    	04F75466-4EA8-5DF6-94A4-B42F1D72FD9D	8.1	https://vulners.com/githubexploit/04F75466-4EA8-5DF6-94A4-B42F1D72FD9D	*EXPLOIT*
    	037A8AB9-EB74-5605-9B15-6A2631078AE9	8.1	https://vulners.com/githubexploit/037A8AB9-EB74-5605-9B15-6A2631078AE9	*EXPLOIT*
    	PACKETSTORM:140070	7.8	https://vulners.com/packetstorm/PACKETSTORM:140070	*EXPLOIT*
    	EXPLOITPACK:5BCA798C6BA71FAE29334297EC0B6A09	7.8	https://vulners.com/exploitpack/EXPLOITPACK:5BCA798C6BA71FAE29334297EC0B6A09	*EXPLOIT*
    	EDB-ID:40888	7.8	https://vulners.com/exploitdb/EDB-ID:40888	*EXPLOIT*
    	CVE-2026-106583	7.8	https://vulners.com/cve/CVE-2026-106583
    	CVE-2020-15778	7.8	https://vulners.com/cve/CVE-2020-15778
    	CVE-2016-6515	7.8	https://vulners.com/cve/CVE-2016-6515
    	CVE-2016-10012	7.8	https://vulners.com/cve/CVE-2016-10012
    	CVE-2015-8325	7.8	https://vulners.com/cve/CVE-2015-8325
    	C94132FD-1FA5-5342-B6EE-0DAF45EEFFE3	7.8	https://vulners.com/githubexploit/C94132FD-1FA5-5342-B6EE-0DAF45EEFFE3	*EXPLOIT*
    	991D2CC4-0E09-5745-97A2-4917461BD6EC	7.8	https://vulners.com/githubexploit/991D2CC4-0E09-5745-97A2-4917461BD6EC	*EXPLOIT*
    	312165E3-7FD9-5769-BDA3-4129BE9114D6	7.8	https://vulners.com/githubexploit/312165E3-7FD9-5769-BDA3-4129BE9114D6	*EXPLOIT*
    	2E719186-2FED-58A8-A150-762EFBAAA523	7.8	https://vulners.com/gitee/2E719186-2FED-58A8-A150-762EFBAAA523	*EXPLOIT*
    	23CC97BE-7C95-513B-9E73-298C48D74432	7.8	https://vulners.com/githubexploit/23CC97BE-7C95-513B-9E73-298C48D74432	*EXPLOIT*
    	1337DAY-ID-26494	7.8	https://vulners.com/zdt/1337DAY-ID-26494	*EXPLOIT*
    	10213DBE-F683-58BB-B6D3-353173626207	7.8	https://vulners.com/githubexploit/10213DBE-F683-58BB-B6D3-353173626207	*EXPLOIT*
    	EDB-ID:40963	7.5	https://vulners.com/exploitdb/EDB-ID:40963	*EXPLOIT*
    	CVE-2026-60000	7.5	https://vulners.com/cve/CVE-2026-60000
    	CVE-2026-59999	7.5	https://vulners.com/cve/CVE-2026-59999
    	CVE-2026-106555	7.5	https://vulners.com/cve/CVE-2026-106555
    	CVE-2026-106553	7.5	https://vulners.com/cve/CVE-2026-106553
    	CVE-2016-10708	7.5	https://vulners.com/cve/CVE-2016-10708
    	CVE-2016-10009	7.5	https://vulners.com/cve/CVE-2016-10009
    	CF52FA19-B5DB-5D14-B50F-2411851976E2	7.5	https://vulners.com/githubexploit/CF52FA19-B5DB-5D14-B50F-2411851976E2	*EXPLOIT*
    	1337DAY-ID-26576	7.5	https://vulners.com/zdt/1337DAY-ID-26576	*EXPLOIT*
    	SSV:92580	7.0	https://vulners.com/seebug/SSV:92580	*EXPLOIT*
    	EDB-ID:40962	7.0	https://vulners.com/exploitdb/EDB-ID:40962	*EXPLOIT*
    	CVE-2021-41617	7.0	https://vulners.com/cve/CVE-2021-41617
    	CVE-2016-10010	7.0	https://vulners.com/cve/CVE-2016-10010
    	CVE-2015-6564	7.0	https://vulners.com/cve/CVE-2015-6564
    	284B94FC-FD5D-5C47-90EA-47900DAD1D1E	7.0	https://vulners.com/githubexploit/284B94FC-FD5D-5C47-90EA-47900DAD1D1E	*EXPLOIT*
    	CNVD-2015-05760	6.9	https://vulners.com/cnvd/CNVD-2015-05760
    	1337DAY-ID-26577	6.9	https://vulners.com/zdt/1337DAY-ID-26577	*EXPLOIT*
    	EDB-ID:46516	6.8	https://vulners.com/exploitdb/EDB-ID:46516	*EXPLOIT*
    	EDB-ID:46193	6.8	https://vulners.com/exploitdb/EDB-ID:46193	*EXPLOIT*
    	CVE-2019-6110	6.8	https://vulners.com/cve/CVE-2019-6110
    	CVE-2019-6109	6.8	https://vulners.com/cve/CVE-2019-6109
    	1337DAY-ID-32328	6.8	https://vulners.com/zdt/1337DAY-ID-32328	*EXPLOIT*
    	1337DAY-ID-32009	6.8	https://vulners.com/zdt/1337DAY-ID-32009	*EXPLOIT*
    	DB7C1CC7-4DB6-55E0-BC0B-5059FBF3AE16	6.5	https://vulners.com/githubexploit/DB7C1CC7-4DB6-55E0-BC0B-5059FBF3AE16	*EXPLOIT*
    	D104D2BF-ED22-588B-A9B2-3CCC562FE8C0	6.5	https://vulners.com/githubexploit/D104D2BF-ED22-588B-A9B2-3CCC562FE8C0	*EXPLOIT*
    	CVE-2026-60001	6.5	https://vulners.com/cve/CVE-2026-60001
    	CVE-2026-59998	6.5	https://vulners.com/cve/CVE-2026-59998
    	CVE-2026-35387	6.5	https://vulners.com/cve/CVE-2026-35387
    	CVE-2026-106585	6.5	https://vulners.com/cve/CVE-2026-106585
    	CVE-2026-106552	6.5	https://vulners.com/cve/CVE-2026-106552
    	CVE-2023-51385	6.5	https://vulners.com/cve/CVE-2023-51385
    	C07ADB46-24B8-57B7-B375-9C761F4750A2	6.5	https://vulners.com/githubexploit/C07ADB46-24B8-57B7-B375-9C761F4750A2	*EXPLOIT*
    	A88CDD3E-67CC-51CC-97FB-AB0CACB6B08C	6.5	https://vulners.com/githubexploit/A88CDD3E-67CC-51CC-97FB-AB0CACB6B08C	*EXPLOIT*
    	65B15AA1-2A8D-53C1-9499-69EBA3619F1C	6.5	https://vulners.com/githubexploit/65B15AA1-2A8D-53C1-9499-69EBA3619F1C	*EXPLOIT*
    	5325A9D6-132B-590C-BDEF-0CB105252732	6.5	https://vulners.com/gitee/5325A9D6-132B-590C-BDEF-0CB105252732	*EXPLOIT*
    	530326CF-6AB3-5643-AA16-73DC8CB44742	6.5	https://vulners.com/githubexploit/530326CF-6AB3-5643-AA16-73DC8CB44742	*EXPLOIT*
    	SSV:91041	6.4	https://vulners.com/seebug/SSV:91041	*EXPLOIT*
    	EDB-ID:40858	6.4	https://vulners.com/exploitdb/EDB-ID:40858	*EXPLOIT*
    	EDB-ID:39569	6.4	https://vulners.com/exploitdb/EDB-ID:39569	*EXPLOIT*
    	CVE-2016-3115	6.4	https://vulners.com/cve/CVE-2016-3115
    	CVE-2015-6563	6.4	https://vulners.com/cve/CVE-2015-6563
    	CVE-2016-10011	6.2	https://vulners.com/cve/CVE-2016-10011
    	SSV:97503	5.9	https://vulners.com/seebug/SSV:97503	*EXPLOIT*
    	SSV:92147	5.9	https://vulners.com/seebug/SSV:92147	*EXPLOIT*
    	PACKETSTORM:181223	5.9	https://vulners.com/packetstorm/PACKETSTORM:181223	*EXPLOIT*
    	FEF0EB06-770B-5ADF-857C-1704B7AC3FE4	5.9	https://vulners.com/githubexploit/FEF0EB06-770B-5ADF-857C-1704B7AC3FE4	*EXPLOIT*
    	FD2E0EBA-ED84-5304-8862-84BCDEB2F288	5.9	https://vulners.com/githubexploit/FD2E0EBA-ED84-5304-8862-84BCDEB2F288	*EXPLOIT*
    	EDB-ID:45939	5.9	https://vulners.com/exploitdb/EDB-ID:45939	*EXPLOIT*
    	EDB-ID:45233	5.9	https://vulners.com/exploitdb/EDB-ID:45233	*EXPLOIT*
    	EDB-ID:45210	5.9	https://vulners.com/exploitdb/EDB-ID:45210	*EXPLOIT*
    	EDB-ID:40136	5.9	https://vulners.com/exploitdb/EDB-ID:40136	*EXPLOIT*
    	EDB-ID:40113	5.9	https://vulners.com/exploitdb/EDB-ID:40113	*EXPLOIT*
    	DEEA8338-835B-5FEC-A634-43ACD1473A3C	5.9	https://vulners.com/githubexploit/DEEA8338-835B-5FEC-A634-43ACD1473A3C	*EXPLOIT*
    	CVE-2023-48795	5.9	https://vulners.com/cve/CVE-2023-48795
    	CVE-2020-14145	5.9	https://vulners.com/cve/CVE-2020-14145
    	CVE-2019-6111	5.9	https://vulners.com/cve/CVE-2019-6111
    	CVE-2018-15473	5.9	https://vulners.com/cve/CVE-2018-15473
    	CVE-2016-6210	5.9	https://vulners.com/cve/CVE-2016-6210
    	CNVD-2021-25272	5.9	https://vulners.com/cnvd/CNVD-2021-25272
    	C7606007-4561-5AC5-8597-A7DF7A3C1D59	5.9	https://vulners.com/githubexploit/C7606007-4561-5AC5-8597-A7DF7A3C1D59	*EXPLOIT*
    	A4C45A40-ADC5-50EF-8FFC-4047AA0F987B	5.9	https://vulners.com/githubexploit/A4C45A40-ADC5-50EF-8FFC-4047AA0F987B	*EXPLOIT*
    	A02ABE85-E4E3-5852-A59D-DF288CB8160A	5.9	https://vulners.com/githubexploit/A02ABE85-E4E3-5852-A59D-DF288CB8160A	*EXPLOIT*
    	999F3EF8-6D45-5F10-A4C8-6185D82D4552	5.9	https://vulners.com/githubexploit/999F3EF8-6D45-5F10-A4C8-6185D82D4552	*EXPLOIT*
    	95701F45-FA5E-5035-90A2-A0183EF1CCA5	5.9	https://vulners.com/githubexploit/95701F45-FA5E-5035-90A2-A0183EF1CCA5	*EXPLOIT*
    	90F45F40-4CF1-545D-972F-4530B2738C72	5.9	https://vulners.com/githubexploit/90F45F40-4CF1-545D-972F-4530B2738C72	*EXPLOIT*
    	721F040C-37BC-59E1-9433-01A2EAC2E755	5.9	https://vulners.com/githubexploit/721F040C-37BC-59E1-9433-01A2EAC2E755	*EXPLOIT*
    	6D74A425-60A7-557A-B469-1DD96A2D8FF8	5.9	https://vulners.com/githubexploit/6D74A425-60A7-557A-B469-1DD96A2D8FF8	*EXPLOIT*
    	4DD56DFB-86AE-5262-A5E4-3AA55E050545	5.9	https://vulners.com/githubexploit/4DD56DFB-86AE-5262-A5E4-3AA55E050545	*EXPLOIT*
    	32304E7C-031F-5A78-BB44-055EAD604888	5.9	https://vulners.com/githubexploit/32304E7C-031F-5A78-BB44-055EAD604888	*EXPLOIT*
    	03AE9597-DA58-534C-8334-BA06BC561575	5.9	https://vulners.com/gitee/03AE9597-DA58-534C-8334-BA06BC561575	*EXPLOIT*
    	EXPLOITPACK:98FE96309F9524B8C84C508837551A19	5.8	https://vulners.com/exploitpack/EXPLOITPACK:98FE96309F9524B8C84C508837551A19	*EXPLOIT*
    	EXPLOITPACK:5330EA02EBDE345BFC9D6DDDD97F9E97	5.8	https://vulners.com/exploitpack/EXPLOITPACK:5330EA02EBDE345BFC9D6DDDD97F9E97	*EXPLOIT*
    	PACKETSTORM:140019	5.5	https://vulners.com/packetstorm/PACKETSTORM:140019	*EXPLOIT*
    	PACKETSTORM:136251	5.5	https://vulners.com/packetstorm/PACKETSTORM:136251	*EXPLOIT*
    	PACKETSTORM:136234	5.5	https://vulners.com/packetstorm/PACKETSTORM:136234	*EXPLOIT*
    	EXPLOITPACK:F92411A645D85F05BDBD274FD222226F	5.5	https://vulners.com/exploitpack/EXPLOITPACK:F92411A645D85F05BDBD274FD222226F	*EXPLOIT*
    	EXPLOITPACK:9F2E746846C3C623A27A441281EAD138	5.5	https://vulners.com/exploitpack/EXPLOITPACK:9F2E746846C3C623A27A441281EAD138	*EXPLOIT*
    	EXPLOITPACK:1902C998CBF9154396911926B4C3B330	5.5	https://vulners.com/exploitpack/EXPLOITPACK:1902C998CBF9154396911926B4C3B330	*EXPLOIT*
    	1337DAY-ID-25388	5.5	https://vulners.com/zdt/1337DAY-ID-25388	*EXPLOIT*
    	CVE-2026-59997	5.4	https://vulners.com/cve/CVE-2026-59997
    	CVE-2026-59996	5.4	https://vulners.com/cve/CVE-2026-59996
    	CVE-2026-59995	5.4	https://vulners.com/cve/CVE-2026-59995
    	FD18B68B-C0A6-562E-A8C8-781B225F15B0	5.3	https://vulners.com/githubexploit/FD18B68B-C0A6-562E-A8C8-781B225F15B0	*EXPLOIT*
    	E9EC0911-E2E1-52A7-B2F4-D0065C6A3057	5.3	https://vulners.com/githubexploit/E9EC0911-E2E1-52A7-B2F4-D0065C6A3057	*EXPLOIT*
    	CVE-2018-20685	5.3	https://vulners.com/cve/CVE-2018-20685
    	CVE-2018-15919	5.3	https://vulners.com/cve/CVE-2018-15919
    	CVE-2017-15906	5.3	https://vulners.com/cve/CVE-2017-15906
    	CVE-2016-20012	5.3	https://vulners.com/cve/CVE-2016-20012
    	CNVD-2018-20962	5.3	https://vulners.com/cnvd/CNVD-2018-20962
    	CNVD-2018-20960	5.3	https://vulners.com/cnvd/CNVD-2018-20960
    	A9E6F50E-E7FC-51D0-9C93-A43461469FA2	5.3	https://vulners.com/githubexploit/A9E6F50E-E7FC-51D0-9C93-A43461469FA2	*EXPLOIT*
    	A801235B-9835-5BA8-B8FE-23B7FFCABD66	5.3	https://vulners.com/githubexploit/A801235B-9835-5BA8-B8FE-23B7FFCABD66	*EXPLOIT*
    	8DD1D813-FD5A-5B26-867A-CE7CAC9FEEDF	5.3	https://vulners.com/gitee/8DD1D813-FD5A-5B26-867A-CE7CAC9FEEDF	*EXPLOIT*
    	4F2FBB06-E601-5EAD-9679-3395D24057DD	5.3	https://vulners.com/githubexploit/4F2FBB06-E601-5EAD-9679-3395D24057DD	*EXPLOIT*
    	486BB6BC-9C26-597F-B865-D0E904FDA984	5.3	https://vulners.com/githubexploit/486BB6BC-9C26-597F-B865-D0E904FDA984	*EXPLOIT*
    	2385176A-820F-5469-AB09-C340264F2B2F	5.3	https://vulners.com/gitee/2385176A-820F-5469-AB09-C340264F2B2F	*EXPLOIT*
    	1337DAY-ID-31730	5.3	https://vulners.com/zdt/1337DAY-ID-31730	*EXPLOIT*
    	SSH_ENUM	5.0	https://vulners.com/canvas/SSH_ENUM	*EXPLOIT*
    	PACKETSTORM:150621	5.0	https://vulners.com/packetstorm/PACKETSTORM:150621	*EXPLOIT*
    	EXPLOITPACK:F957D7E8A0CC1E23C3C649B764E13FB0	5.0	https://vulners.com/exploitpack/EXPLOITPACK:F957D7E8A0CC1E23C3C649B764E13FB0	*EXPLOIT*
    	EXPLOITPACK:EBDBC5685E3276D648B4D14B75563283	5.0	https://vulners.com/exploitpack/EXPLOITPACK:EBDBC5685E3276D648B4D14B75563283	*EXPLOIT*
    	CVE-2026-73282	4.8	https://vulners.com/cve/CVE-2026-73282
    	EXPLOITPACK:802AF3229492E147A5F09C7F2B27C6DF	4.3	https://vulners.com/exploitpack/EXPLOITPACK:802AF3229492E147A5F09C7F2B27C6DF	*EXPLOIT*
    	EXPLOITPACK:5652DDAA7FE452E19AC0DC1CD97BA3EF	4.3	https://vulners.com/exploitpack/EXPLOITPACK:5652DDAA7FE452E19AC0DC1CD97BA3EF	*EXPLOIT*
    	CVE-2026-106586	4.3	https://vulners.com/cve/CVE-2026-106586
    	CVE-2015-5352	4.3	https://vulners.com/cve/CVE-2015-5352
    	CNVD-2015-04413	4.3	https://vulners.com/cnvd/CNVD-2015-04413
    	1337DAY-ID-25440	4.3	https://vulners.com/zdt/1337DAY-ID-25440	*EXPLOIT*
    	1337DAY-ID-25438	4.3	https://vulners.com/zdt/1337DAY-ID-25438	*EXPLOIT*
    	CVE-2026-106582	3.7	https://vulners.com/cve/CVE-2026-106582
    	CVE-2021-36368	3.7	https://vulners.com/cve/CVE-2021-36368
    	CVE-2026-106587	3.6	https://vulners.com/cve/CVE-2026-106587
    	CVE-2025-61985	3.6	https://vulners.com/cve/CVE-2025-61985
    	CVE-2025-61984	3.6	https://vulners.com/cve/CVE-2025-61984
    	B7EACB4F-A5CF-5C5A-809F-E03CCE2AB150	3.6	https://vulners.com/githubexploit/B7EACB4F-A5CF-5C5A-809F-E03CCE2AB150	*EXPLOIT*
    	4C6E2182-0E99-5626-83F6-1646DD648C57	3.6	https://vulners.com/githubexploit/4C6E2182-0E99-5626-83F6-1646DD648C57	*EXPLOIT*
    	CVE-2026-73281	3.5	https://vulners.com/cve/CVE-2026-73281
    	CVE-2026-106584	3.3	https://vulners.com/cve/CVE-2026-106584
    	CVE-2026-106588	3.1	https://vulners.com/cve/CVE-2026-106588
    	CVE-2026-106589	2.9	https://vulners.com/cve/CVE-2026-106589
    	CVE-2026-73283	2.5	https://vulners.com/cve/CVE-2026-73283
    	CVE-2026-35388	2.5	https://vulners.com/cve/CVE-2026-35388
    	CNVD-2015-05761	1.9	https://vulners.com/cnvd/CNVD-2015-05761
    	PACKETSTORM:151227	0.0	https://vulners.com/packetstorm/PACKETSTORM:151227	*EXPLOIT*
    	PACKETSTORM:140261	0.0	https://vulners.com/packetstorm/PACKETSTORM:140261	*EXPLOIT*
    	PACKETSTORM:138006	0.0	https://vulners.com/packetstorm/PACKETSTORM:138006	*EXPLOIT*
    	PACKETSTORM:137942	0.0	https://vulners.com/packetstorm/PACKETSTORM:137942	*EXPLOIT*
    	CNVD-2015-04895	0.0	https://vulners.com/cnvd/CNVD-2015-04895
    	1337DAY-ID-30937	0.0	https://vulners.com/zdt/1337DAY-ID-30937	*EXPLOIT*
    	1337DAY-ID-26468	0.0	https://vulners.com/zdt/1337DAY-ID-26468	*EXPLOIT*
    	1337DAY-ID-25391	0.0	https://vulners.com/zdt/1337DAY-ID-25391	*EXPLOIT* </pre></td>
</tr>
<tr class="open">
<td>80</td>
<td>tcp</td>
<td>open</td>
<td>http </td>
<td>syn-ack</td>
<td>Apache httpd </td>
<td>2.4.7 </td>
<td> </td>
</tr>
<tr class="script">
<td></td>
<td>http-dombased-xss </td>
<td colspan="6"><pre>Couldn't find any DOM based XSS. </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-stored-xss </td>
<td colspan="6"><pre>Couldn't find any stored XSS vulnerabilities. </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-server-header </td>
<td colspan="6"><pre>Apache/2.4.7 (Ubuntu) </pre></td>
</tr>
<tr class="script">
<td></td>
<td>vulners </td>
<td colspan="6"><pre>
  cpe:/a:apache:http_server:2.4.7: 
    	3E6BA608-776F-5B1F-9BA5-589CD2A5A351	10.0	https://vulners.com/gitee/3E6BA608-776F-5B1F-9BA5-589CD2A5A351	*EXPLOIT*
    	PACKETSTORM:176334	9.8	https://vulners.com/packetstorm/PACKETSTORM:176334	*EXPLOIT*
    	PACKETSTORM:171631	9.8	https://vulners.com/packetstorm/PACKETSTORM:171631	*EXPLOIT*
    	MEND:CVE-2026-59797	9.8	https://vulners.com/mend/MEND:CVE-2026-59797
    	MEND:CVE-2026-56154	9.8	https://vulners.com/mend/MEND:CVE-2026-56154
    	MEND:CVE-2026-44631	9.8	https://vulners.com/mend/MEND:CVE-2026-44631
    	MEND:CVE-2026-29167	9.8	https://vulners.com/mend/MEND:CVE-2026-29167
    	HTTPD:E8492EE5729E8FB514D3C0EE370C9BC6	9.8	https://vulners.com/httpd/HTTPD:E8492EE5729E8FB514D3C0EE370C9BC6
    	HTTPD:C072933AA965A86DA3E2C9172FFC1569	9.8	https://vulners.com/httpd/HTTPD:C072933AA965A86DA3E2C9172FFC1569
    	HTTPD:A1BBCE110E077FFBF4469D4F06DB9293	9.8	https://vulners.com/httpd/HTTPD:A1BBCE110E077FFBF4469D4F06DB9293
    	HTTPD:A09F9CEBE0B7C39EDA0480FEAEF4FE9D	9.8	https://vulners.com/httpd/HTTPD:A09F9CEBE0B7C39EDA0480FEAEF4FE9D
    	HTTPD:9BCBE3C14201AFC4B0F36F15CB40C0F8	9.8	https://vulners.com/httpd/HTTPD:9BCBE3C14201AFC4B0F36F15CB40C0F8
    	HTTPD:9AD76A782F4E66676719E36B64777A7A	9.8	https://vulners.com/httpd/HTTPD:9AD76A782F4E66676719E36B64777A7A
    	HTTPD:650C6B8A1FEAD1FBD1AF9746142659F9	9.8	https://vulners.com/httpd/HTTPD:650C6B8A1FEAD1FBD1AF9746142659F9
    	HTTPD:2BE0032A6ABE7CC52906DBAAFE0E448E	9.8	https://vulners.com/httpd/HTTPD:2BE0032A6ABE7CC52906DBAAFE0E448E
    	HTTPD:1F84410918227CC81FA7C000C4F999A3	9.8	https://vulners.com/httpd/HTTPD:1F84410918227CC81FA7C000C4F999A3
    	HTTPD:156974A46CA46AF26CC4140D00F7EB10	9.8	https://vulners.com/httpd/HTTPD:156974A46CA46AF26CC4140D00F7EB10
    	EDB-ID:51193	9.8	https://vulners.com/exploitdb/EDB-ID:51193	*EXPLOIT*
    	EAA88933-B773-535C-8E65-20383D59A2FE	9.8	https://vulners.com/githubexploit/EAA88933-B773-535C-8E65-20383D59A2FE	*EXPLOIT*
    	D5084D51-C8DF-5CBA-BC26-ACF2E33F8E52	9.8	https://vulners.com/githubexploit/D5084D51-C8DF-5CBA-BC26-ACF2E33F8E52	*EXPLOIT*
    	CVE-2026-59797	9.8	https://vulners.com/cve/CVE-2026-59797
    	CVE-2026-57941	9.8	https://vulners.com/cve/CVE-2026-57941
    	CVE-2026-56154	9.8	https://vulners.com/cve/CVE-2026-56154
    	CVE-2026-44631	9.8	https://vulners.com/cve/CVE-2026-44631
    	CVE-2026-29167	9.8	https://vulners.com/cve/CVE-2026-29167
    	CVE-2026-28780	9.8	https://vulners.com/cve/CVE-2026-28780
    	CVE-2024-38476	9.8	https://vulners.com/cve/CVE-2024-38476
    	CVE-2024-38474	9.8	https://vulners.com/cve/CVE-2024-38474
    	CVE-2023-25690	9.8	https://vulners.com/cve/CVE-2023-25690
    	CVE-2022-31813	9.8	https://vulners.com/cve/CVE-2022-31813
    	CVE-2022-23943	9.8	https://vulners.com/cve/CVE-2022-23943
    	CVE-2022-22720	9.8	https://vulners.com/cve/CVE-2022-22720
    	CVE-2021-44790	9.8	https://vulners.com/cve/CVE-2021-44790
    	CVE-2021-39275	9.8	https://vulners.com/cve/CVE-2021-39275
    	CVE-2021-26691	9.8	https://vulners.com/cve/CVE-2021-26691
    	CVE-2018-1312	9.8	https://vulners.com/cve/CVE-2018-1312
    	CVE-2017-7679	9.8	https://vulners.com/cve/CVE-2017-7679
    	CVE-2017-3169	9.8	https://vulners.com/cve/CVE-2017-3169
    	CVE-2017-3167	9.8	https://vulners.com/cve/CVE-2017-3167
    	CNVD-2024-36391	9.8	https://vulners.com/cnvd/CNVD-2024-36391
    	CNVD-2024-36388	9.8	https://vulners.com/cnvd/CNVD-2024-36388
    	CNVD-2022-51061	9.8	https://vulners.com/cnvd/CNVD-2022-51061
    	CNVD-2022-41640	9.8	https://vulners.com/cnvd/CNVD-2022-41640
    	CNVD-2022-03225	9.8	https://vulners.com/cnvd/CNVD-2022-03225
    	CNVD-2021-102386	9.8	https://vulners.com/cnvd/CNVD-2021-102386
    	B6297446-2DDD-52BA-B508-29A748A5D2CC	9.8	https://vulners.com/githubexploit/B6297446-2DDD-52BA-B508-29A748A5D2CC	*EXPLOIT*
    	A8E17CED-DB4F-5C45-A53C-B855BE32362A	9.8	https://vulners.com/githubexploit/A8E17CED-DB4F-5C45-A53C-B855BE32362A	*EXPLOIT*
    	8E87BD16-50BA-5CA2-9911-D892DAC57FF1	9.8	https://vulners.com/githubexploit/8E87BD16-50BA-5CA2-9911-D892DAC57FF1	*EXPLOIT*
    	64A540A8-D918-5BEA-8F60-987F97B27A0C	9.8	https://vulners.com/githubexploit/64A540A8-D918-5BEA-8F60-987F97B27A0C	*EXPLOIT*
    	5C1BB960-90C1-5EBF-9BEF-F58BFFDFEED9	9.8	https://vulners.com/githubexploit/5C1BB960-90C1-5EBF-9BEF-F58BFFDFEED9	*EXPLOIT*
    	4DFF7163-45F2-5F1B-8C53-0A2457A04735	9.8	https://vulners.com/githubexploit/4DFF7163-45F2-5F1B-8C53-0A2457A04735	*EXPLOIT*
    	3F17CA20-788F-5C45-88B3-E12DB2979B7B	9.8	https://vulners.com/githubexploit/3F17CA20-788F-5C45-88B3-E12DB2979B7B	*EXPLOIT*
    	1337DAY-ID-39214	9.8	https://vulners.com/zdt/1337DAY-ID-39214	*EXPLOIT*
    	1337DAY-ID-38427	9.8	https://vulners.com/zdt/1337DAY-ID-38427	*EXPLOIT*
    	0DB60346-03B6-5FEE-93D7-FF5757D225AA	9.8	https://vulners.com/gitee/0DB60346-03B6-5FEE-93D7-FF5757D225AA	*EXPLOIT*
    	MEND:CVE-2026-73636	9.2	https://vulners.com/mend/MEND:CVE-2026-73636
    	MEND:CVE-2026-42535	9.1	https://vulners.com/mend/MEND:CVE-2026-42535
    	MEND:CVE-2025-49812	9.1	https://vulners.com/mend/MEND:CVE-2025-49812
    	KS:SCANNER-HTTP-CVE_2024_38475_DETECT	9.1	https://vulners.com/kittysploit/KS:SCANNER-HTTP-CVE_2024_38475_DETECT	*EXPLOIT*
    	HTTPD:D868A1E68FB46E2CF5486281DCDB59CF	9.1	https://vulners.com/httpd/HTTPD:D868A1E68FB46E2CF5486281DCDB59CF
    	HTTPD:509B04B8CC51879DD0A561AC4FDBE0A6	9.1	https://vulners.com/httpd/HTTPD:509B04B8CC51879DD0A561AC4FDBE0A6
    	HTTPD:2C227652EE0B3B961706AAFCACA3D1E1	9.1	https://vulners.com/httpd/HTTPD:2C227652EE0B3B961706AAFCACA3D1E1
    	FD2EE3A5-BAEA-5845-BA35-E6889992214F	9.1	https://vulners.com/githubexploit/FD2EE3A5-BAEA-5845-BA35-E6889992214F	*EXPLOIT*
    	FBC8A8BE-F00A-5B6D-832E-F99A72E7A3F7	9.1	https://vulners.com/githubexploit/FBC8A8BE-F00A-5B6D-832E-F99A72E7A3F7	*EXPLOIT*
    	E606D7F4-5FA2-5907-B30E-367D6FFECD89	9.1	https://vulners.com/githubexploit/E606D7F4-5FA2-5907-B30E-367D6FFECD89	*EXPLOIT*
    	D8A19443-2A37-5592-8955-F614504AAF45	9.1	https://vulners.com/githubexploit/D8A19443-2A37-5592-8955-F614504AAF45	*EXPLOIT*
    	CVE-2026-89282	9.1	https://vulners.com/cve/CVE-2026-89282
    	CVE-2026-42535	9.1	https://vulners.com/cve/CVE-2026-42535
    	CVE-2024-40898	9.1	https://vulners.com/cve/CVE-2024-40898
    	CVE-2024-38475	9.1	https://vulners.com/cve/CVE-2024-38475
    	CVE-2022-28615	9.1	https://vulners.com/cve/CVE-2022-28615
    	CVE-2022-22721	9.1	https://vulners.com/cve/CVE-2022-22721
    	CVE-2017-9788	9.1	https://vulners.com/cve/CVE-2017-9788
    	CNVD-2024-36387	9.1	https://vulners.com/cnvd/CNVD-2024-36387
    	CNVD-2024-33814	9.1	https://vulners.com/cnvd/CNVD-2024-33814
    	CNVD-2022-51060	9.1	https://vulners.com/cnvd/CNVD-2022-51060
    	CNVD-2022-41638	9.1	https://vulners.com/cnvd/CNVD-2022-41638
    	B5E74010-A082-5ECE-AB37-623A5B33FE7D	9.1	https://vulners.com/githubexploit/B5E74010-A082-5ECE-AB37-623A5B33FE7D	*EXPLOIT*
    	704E98B8-3443-5ACE-B86E-C5DB7C712E71	9.1	https://vulners.com/githubexploit/704E98B8-3443-5ACE-B86E-C5DB7C712E71	*EXPLOIT*
    	5418A85B-F4B7-5BBD-B106-0800AC961C7A	9.1	https://vulners.com/githubexploit/5418A85B-F4B7-5BBD-B106-0800AC961C7A	*EXPLOIT*
    	HTTPD:1B3D546A8500818AAC5B1359FE11A7E4	9.0	https://vulners.com/httpd/HTTPD:1B3D546A8500818AAC5B1359FE11A7E4
    	CVE-2022-36760	9.0	https://vulners.com/cve/CVE-2022-36760
    	CVE-2021-40438	9.0	https://vulners.com/cve/CVE-2021-40438
    	CNVD-2023-30860	9.0	https://vulners.com/cnvd/CNVD-2023-30860
    	CNVD-2022-03224	9.0	https://vulners.com/cnvd/CNVD-2022-03224
    	C6B394E3-716E-58A8-A358-9E31F39A8335	9.0	https://vulners.com/githubexploit/C6B394E3-716E-58A8-A358-9E31F39A8335	*EXPLOIT*
    	AE3EF1CC-A0C3-5CB7-A6EF-4DAAAFA59C8C	9.0	https://vulners.com/githubexploit/AE3EF1CC-A0C3-5CB7-A6EF-4DAAAFA59C8C	*EXPLOIT*
    	9D9B3F4D-6B5C-5377-BE39-F1C432C9E457	9.0	https://vulners.com/githubexploit/9D9B3F4D-6B5C-5377-BE39-F1C432C9E457	*EXPLOIT*
    	8AFB43C5-ABD4-52AD-BB19-24D7884FF2A2	9.0	https://vulners.com/githubexploit/8AFB43C5-ABD4-52AD-BB19-24D7884FF2A2	*EXPLOIT*
    	7F48C6CF-47B2-5AF9-B6FD-1735FB2A95B2	9.0	https://vulners.com/githubexploit/7F48C6CF-47B2-5AF9-B6FD-1735FB2A95B2	*EXPLOIT*
    	36618CA8-9316-59CA-B748-82F15F407C4F	9.0	https://vulners.com/githubexploit/36618CA8-9316-59CA-B748-82F15F407C4F	*EXPLOIT*
    	MEND:CVE-2026-93546	8.8	https://vulners.com/mend/MEND:CVE-2026-93546
    	MEND:CVE-2026-24072	8.8	https://vulners.com/mend/MEND:CVE-2026-24072
    	CVE-2026-93546	8.8	https://vulners.com/cve/CVE-2026-93546
    	CVE-2026-24072	8.8	https://vulners.com/cve/CVE-2026-24072
    	40379BCA-07F4-5401-B618-4640793D350D	8.8	https://vulners.com/githubexploit/40379BCA-07F4-5401-B618-4640793D350D	*EXPLOIT*
    	MEND:CVE-2026-63686	8.7	https://vulners.com/mend/MEND:CVE-2026-63686
    	MEND:CVE-2026-63292	8.7	https://vulners.com/mend/MEND:CVE-2026-63292
    	MEND:CVE-2026-63045	8.7	https://vulners.com/mend/MEND:CVE-2026-63045
    	MEND:CVE-2026-59685	8.7	https://vulners.com/mend/MEND:CVE-2026-59685
    	MEND:CVE-2026-56153	8.7	https://vulners.com/mend/MEND:CVE-2026-56153
    	MEND:CVE-2026-48005	8.7	https://vulners.com/mend/MEND:CVE-2026-48005
    	MEND:CVE-2026-47360	8.7	https://vulners.com/mend/MEND:CVE-2026-47360
    	MEND:CVE-2026-46729	8.7	https://vulners.com/mend/MEND:CVE-2026-46729
    	MEND:CVE-2026-42536	8.7	https://vulners.com/mend/MEND:CVE-2026-42536
    	MEND:CVE-2026-34356	8.7	https://vulners.com/mend/MEND:CVE-2026-34356
    	MEND:CVE-2026-34355	8.7	https://vulners.com/mend/MEND:CVE-2026-34355
    	MEND:CVE-2026-34059	8.7	https://vulners.com/mend/MEND:CVE-2026-34059
    	MEND:CVE-2026-29169	8.7	https://vulners.com/mend/MEND:CVE-2026-29169
    	MEND:CVE-2025-59775	8.7	https://vulners.com/mend/MEND:CVE-2025-59775
    	MEND:CVE-2025-58098	8.7	https://vulners.com/mend/MEND:CVE-2025-58098
    	MEND:CVE-2024-47252	8.7	https://vulners.com/mend/MEND:CVE-2024-47252
    	MEND:CVE-2024-43204	8.7	https://vulners.com/mend/MEND:CVE-2024-43204
    	MEND:CVE-2024-42516	8.7	https://vulners.com/mend/MEND:CVE-2024-42516
    	CVE-2026-89281	8.4	https://vulners.com/cve/CVE-2026-89281
    	MEND:CVE-2026-128881	8.3	https://vulners.com/mend/MEND:CVE-2026-128881
    	CVE-2025-58098	8.3	https://vulners.com/cve/CVE-2025-58098
    	HTTPD:A7133572D328CD65C350E33F20834FAD	8.2	https://vulners.com/httpd/HTTPD:A7133572D328CD65C350E33F20834FAD
    	CVE-2021-44224	8.2	https://vulners.com/cve/CVE-2021-44224
    	CNVD-2021-102387	8.2	https://vulners.com/cnvd/CNVD-2021-102387
    	B0A9E5E8-7CCC-5984-9922-A89F11D6BF38	8.2	https://vulners.com/githubexploit/B0A9E5E8-7CCC-5984-9922-A89F11D6BF38	*EXPLOIT*
    	HTTPD:BA2AA2F9CA78BCC3B836D2041D1E15B6	8.1	https://vulners.com/httpd/HTTPD:BA2AA2F9CA78BCC3B836D2041D1E15B6
    	HTTPD:B63E69E936F944F114293D6F4AB8D4D6	8.1	https://vulners.com/httpd/HTTPD:B63E69E936F944F114293D6F4AB8D4D6
    	CVE-2026-73636	8.1	https://vulners.com/cve/CVE-2026-73636
    	CVE-2024-38473	8.1	https://vulners.com/cve/CVE-2024-38473
    	CVE-2017-15715	8.1	https://vulners.com/cve/CVE-2017-15715
    	CVE-2016-5387	8.1	https://vulners.com/cve/CVE-2016-5387
    	CNVD-2016-04948	8.1	https://vulners.com/cnvd/CNVD-2016-04948
    	23079A70-8B37-56D2-9D37-F638EBF7F8B5	8.1	https://vulners.com/githubexploit/23079A70-8B37-56D2-9D37-F638EBF7F8B5	*EXPLOIT*
    	PACKETSTORM:181038	7.5	https://vulners.com/packetstorm/PACKETSTORM:181038	*EXPLOIT*
    	MSF:AUXILIARY-SCANNER-HTTP-APACHE_OPTIONSBLEED-	7.5	https://vulners.com/metasploit/MSF:AUXILIARY-SCANNER-HTTP-APACHE_OPTIONSBLEED-	*EXPLOIT*
    	KS:SCANNER-HTTP-CVE_2017_9798_DETECT	7.5	https://vulners.com/kittysploit/KS:SCANNER-HTTP-CVE_2017_9798_DETECT	*EXPLOIT*
    	HTTPD:F1CFBC9B54DFAD0499179863D36830BB	7.5	https://vulners.com/httpd/HTTPD:F1CFBC9B54DFAD0499179863D36830BB
    	HTTPD:D5C9AD5E120B9B567832B4A5DBD97F43	7.5	https://vulners.com/httpd/HTTPD:D5C9AD5E120B9B567832B4A5DBD97F43
    	HTTPD:C317C7138B4A8BBD54A901D6DDDCB837	7.5	https://vulners.com/httpd/HTTPD:C317C7138B4A8BBD54A901D6DDDCB837
    	HTTPD:C1F57FDC580B58497A5EC5B7D3749F2F	7.5	https://vulners.com/httpd/HTTPD:C1F57FDC580B58497A5EC5B7D3749F2F
    	HTTPD:B1B0A31C4AD388CC6C575931414173E2	7.5	https://vulners.com/httpd/HTTPD:B1B0A31C4AD388CC6C575931414173E2
    	HTTPD:975FD708E753E143E7DFFC23510F802E	7.5	https://vulners.com/httpd/HTTPD:975FD708E753E143E7DFFC23510F802E
    	HTTPD:63F2722DB00DBB3F59C40B40F32363B3	7.5	https://vulners.com/httpd/HTTPD:63F2722DB00DBB3F59C40B40F32363B3
    	HTTPD:6236A32987BAE49DFBF020477B1278DD	7.5	https://vulners.com/httpd/HTTPD:6236A32987BAE49DFBF020477B1278DD
    	HTTPD:60420623F2A716909480F87DB74EE9D7	7.5	https://vulners.com/httpd/HTTPD:60420623F2A716909480F87DB74EE9D7
    	HTTPD:5E6BCDB2F7C53E4EDCE844709D930AF5	7.5	https://vulners.com/httpd/HTTPD:5E6BCDB2F7C53E4EDCE844709D930AF5
    	HTTPD:34AD734658A873D0B091ED78567E6DF4	7.5	https://vulners.com/httpd/HTTPD:34AD734658A873D0B091ED78567E6DF4
    	HTTPD:348811594B4FDD8579A34C563A16F7F6	7.5	https://vulners.com/httpd/HTTPD:348811594B4FDD8579A34C563A16F7F6
    	HTTPD:11D4941ECBB2B14842A64574A692D8D1	7.5	https://vulners.com/httpd/HTTPD:11D4941ECBB2B14842A64574A692D8D1
    	HTTPD:05E6BF2AD317E3658D2938931207AA66	7.5	https://vulners.com/httpd/HTTPD:05E6BF2AD317E3658D2938931207AA66
    	EDB-ID:42745	7.5	https://vulners.com/exploitdb/EDB-ID:42745	*EXPLOIT*
    	EDB-ID:40961	7.5	https://vulners.com/exploitdb/EDB-ID:40961	*EXPLOIT*
    	CVE-2026-63686	7.5	https://vulners.com/cve/CVE-2026-63686
    	CVE-2026-63292	7.5	https://vulners.com/cve/CVE-2026-63292
    	CVE-2026-63045	7.5	https://vulners.com/cve/CVE-2026-63045
    	CVE-2026-59685	7.5	https://vulners.com/cve/CVE-2026-59685
    	CVE-2026-56153	7.5	https://vulners.com/cve/CVE-2026-56153
    	CVE-2026-48005	7.5	https://vulners.com/cve/CVE-2026-48005
    	CVE-2026-46729	7.5	https://vulners.com/cve/CVE-2026-46729
    	CVE-2026-42536	7.5	https://vulners.com/cve/CVE-2026-42536
    	CVE-2026-34356	7.5	https://vulners.com/cve/CVE-2026-34356
    	CVE-2026-34355	7.5	https://vulners.com/cve/CVE-2026-34355
    	CVE-2026-34059	7.5	https://vulners.com/cve/CVE-2026-34059
    	CVE-2026-29169	7.5	https://vulners.com/cve/CVE-2026-29169
    	CVE-2025-59775	7.5	https://vulners.com/cve/CVE-2025-59775
    	CVE-2024-47252	7.5	https://vulners.com/cve/CVE-2024-47252
    	CVE-2024-43394	7.5	https://vulners.com/cve/CVE-2024-43394
    	CVE-2024-43204	7.5	https://vulners.com/cve/CVE-2024-43204
    	CVE-2024-42516	7.5	https://vulners.com/cve/CVE-2024-42516
    	CVE-2024-39573	7.5	https://vulners.com/cve/CVE-2024-39573
    	CVE-2024-38477	7.5	https://vulners.com/cve/CVE-2024-38477
    	CVE-2024-38472	7.5	https://vulners.com/cve/CVE-2024-38472
    	CVE-2023-31122	7.5	https://vulners.com/cve/CVE-2023-31122
    	CVE-2022-30556	7.5	https://vulners.com/cve/CVE-2022-30556
    	CVE-2022-29404	7.5	https://vulners.com/cve/CVE-2022-29404
    	CVE-2022-26377	7.5	https://vulners.com/cve/CVE-2022-26377
    	CVE-2022-22719	7.5	https://vulners.com/cve/CVE-2022-22719
    	CVE-2021-34798	7.5	https://vulners.com/cve/CVE-2021-34798
    	CVE-2021-33193	7.5	https://vulners.com/cve/CVE-2021-33193
    	CVE-2021-26690	7.5	https://vulners.com/cve/CVE-2021-26690
    	CVE-2019-0217	7.5	https://vulners.com/cve/CVE-2019-0217
    	CVE-2018-17199	7.5	https://vulners.com/cve/CVE-2018-17199
    	CVE-2018-1333	7.5	https://vulners.com/cve/CVE-2018-1333
    	CVE-2018-1303	7.5	https://vulners.com/cve/CVE-2018-1303
    	CVE-2017-9798	7.5	https://vulners.com/cve/CVE-2017-9798
    	CVE-2017-15710	7.5	https://vulners.com/cve/CVE-2017-15710
    	CVE-2016-8743	7.5	https://vulners.com/cve/CVE-2016-8743
    	CVE-2016-2161	7.5	https://vulners.com/cve/CVE-2016-2161
    	CVE-2016-0736	7.5	https://vulners.com/cve/CVE-2016-0736
    	CVE-2006-20001	7.5	https://vulners.com/cve/CVE-2006-20001
    	CNVD-2025-30836	7.5	https://vulners.com/cnvd/CNVD-2025-30836
    	CNVD-2025-16614	7.5	https://vulners.com/cnvd/CNVD-2025-16614
    	CNVD-2025-16613	7.5	https://vulners.com/cnvd/CNVD-2025-16613
    	CNVD-2025-16612	7.5	https://vulners.com/cnvd/CNVD-2025-16612
    	CNVD-2025-16609	7.5	https://vulners.com/cnvd/CNVD-2025-16609
    	CNVD-2024-36393	7.5	https://vulners.com/cnvd/CNVD-2024-36393
    	CNVD-2024-36390	7.5	https://vulners.com/cnvd/CNVD-2024-36390
    	CNVD-2024-36389	7.5	https://vulners.com/cnvd/CNVD-2024-36389
    	CNVD-2024-20839	7.5	https://vulners.com/cnvd/CNVD-2024-20839
    	CNVD-2023-93320	7.5	https://vulners.com/cnvd/CNVD-2023-93320
    	CNVD-2023-80558	7.5	https://vulners.com/cnvd/CNVD-2023-80558
    	CNVD-2022-53584	7.5	https://vulners.com/cnvd/CNVD-2022-53584
    	CNVD-2022-51058	7.5	https://vulners.com/cnvd/CNVD-2022-51058
    	CNVD-2022-41639	7.5	https://vulners.com/cnvd/CNVD-2022-41639
    	CNVD-2022-13199	7.5	https://vulners.com/cnvd/CNVD-2022-13199
    	CNVD-2022-03223	7.5	https://vulners.com/cnvd/CNVD-2022-03223
    	CNVD-2019-41283	7.5	https://vulners.com/cnvd/CNVD-2019-41283
    	CNVD-2019-08945	7.5	https://vulners.com/cnvd/CNVD-2019-08945
    	CNVD-2017-13906	7.5	https://vulners.com/cnvd/CNVD-2017-13906
    	CNVD-2016-13233	7.5	https://vulners.com/cnvd/CNVD-2016-13233
    	CNVD-2016-13232	7.5	https://vulners.com/cnvd/CNVD-2016-13232
    	CDC791CD-A414-5ABE-A897-7CFA3C2D3D29	7.5	https://vulners.com/githubexploit/CDC791CD-A414-5ABE-A897-7CFA3C2D3D29	*EXPLOIT*
    	CD6A79B3-8167-5CFD-9FCB-6986FDF0BE1A	7.5	https://vulners.com/githubexploit/CD6A79B3-8167-5CFD-9FCB-6986FDF0BE1A	*EXPLOIT*
    	A0F268C8-7319-5637-82F7-8DAF72D14629	7.5	https://vulners.com/githubexploit/A0F268C8-7319-5637-82F7-8DAF72D14629	*EXPLOIT*
    	92C0957A-F7CF-5B24-B6B3-B6B5F0C22EC9	7.5	https://vulners.com/githubexploit/92C0957A-F7CF-5B24-B6B3-B6B5F0C22EC9	*EXPLOIT*
    	8A1A8D98-62D2-5A2D-8D42-694C66E0D1C4	7.5	https://vulners.com/githubexploit/8A1A8D98-62D2-5A2D-8D42-694C66E0D1C4	*EXPLOIT*
    	870911BF-5AC6-5253-9C61-EEB55CC505CC	7.5	https://vulners.com/githubexploit/870911BF-5AC6-5253-9C61-EEB55CC505CC	*EXPLOIT*
    	857E0BF8-9A29-54C5-82EA-8D7C0798CAA6	7.5	https://vulners.com/githubexploit/857E0BF8-9A29-54C5-82EA-8D7C0798CAA6	*EXPLOIT*
    	45D138AD-BEC6-552A-91EA-8816914CA7F4	7.5	https://vulners.com/githubexploit/45D138AD-BEC6-552A-91EA-8816914CA7F4	*EXPLOIT*
    	CVE-2025-49812	7.4	https://vulners.com/cve/CVE-2025-49812
    	B4DBC08B-FD86-5033-9708-4924C993CEDA	7.4	https://vulners.com/githubexploit/B4DBC08B-FD86-5033-9708-4924C993CEDA	*EXPLOIT*
    	MEND:CVE-2026-73637	7.3	https://vulners.com/mend/MEND:CVE-2026-73637
    	MEND:CVE-2026-44186	7.3	https://vulners.com/mend/MEND:CVE-2026-44186
    	MEND:CVE-2026-44185	7.3	https://vulners.com/mend/MEND:CVE-2026-44185
    	HTTPD:D66D5F45690EBE82B48CC81EF6388EE8	7.3	https://vulners.com/httpd/HTTPD:D66D5F45690EBE82B48CC81EF6388EE8
    	CVE-2026-73637	7.3	https://vulners.com/cve/CVE-2026-73637
    	CVE-2026-44186	7.3	https://vulners.com/cve/CVE-2026-44186
    	CVE-2026-44185	7.3	https://vulners.com/cve/CVE-2026-44185
    	CVE-2023-38709	7.3	https://vulners.com/cve/CVE-2023-38709
    	CVE-2020-35452	7.3	https://vulners.com/cve/CVE-2020-35452
    	CNVD-2024-36395	7.3	https://vulners.com/cnvd/CNVD-2024-36395
    	MEND:CVE-2026-79768	6.9	https://vulners.com/mend/MEND:CVE-2026-79768
    	MEND:CVE-2026-58415	6.9	https://vulners.com/mend/MEND:CVE-2026-58415
    	MEND:CVE-2026-43951	6.9	https://vulners.com/mend/MEND:CVE-2026-43951
    	MEND:CVE-2026-34032	6.9	https://vulners.com/mend/MEND:CVE-2026-34032
    	MEND:CVE-2026-33857	6.9	https://vulners.com/mend/MEND:CVE-2026-33857
    	MEND:CVE-2026-33523	6.9	https://vulners.com/mend/MEND:CVE-2026-33523
    	MEND:CVE-2026-33007	6.9	https://vulners.com/mend/MEND:CVE-2026-33007
    	MEND:CVE-2025-65082	6.9	https://vulners.com/mend/MEND:CVE-2025-65082
    	PACKETSTORM:127546	6.8	https://vulners.com/packetstorm/PACKETSTORM:127546	*EXPLOIT*
    	MEND:CVE-2026-44119	6.8	https://vulners.com/mend/MEND:CVE-2026-44119
    	HTTPD:3EDB21E49474605400D2476536BB9C24	6.8	https://vulners.com/httpd/HTTPD:3EDB21E49474605400D2476536BB9C24
    	EDB-ID:34133	6.8	https://vulners.com/exploitdb/EDB-ID:34133	*EXPLOIT*
    	CVE-2014-0226	6.8	https://vulners.com/cve/CVE-2014-0226
    	1337DAY-ID-22451	6.8	https://vulners.com/zdt/1337DAY-ID-22451	*EXPLOIT*
    	CVE-2026-43951	6.5	https://vulners.com/cve/CVE-2026-43951
    	CVE-2026-33523	6.5	https://vulners.com/cve/CVE-2026-33523
    	CVE-2025-65082	6.5	https://vulners.com/cve/CVE-2025-65082
    	CNVD-2025-30833	6.5	https://vulners.com/cnvd/CNVD-2025-30833
    	MEND:CVE-2026-33006	6.3	https://vulners.com/mend/MEND:CVE-2026-33006
    	MEND:CVE-2026-130902	6.3	https://vulners.com/mend/MEND:CVE-2026-130902
    	CVE-2024-24795	6.3	https://vulners.com/cve/CVE-2024-24795
    	CNVD-2024-36394	6.3	https://vulners.com/cnvd/CNVD-2024-36394
    	MEND:CVE-2026-29170	6.1	https://vulners.com/mend/MEND:CVE-2026-29170
    	KS:SCANNER-HTTP-CVE_2019_10098_DETECT	6.1	https://vulners.com/kittysploit/KS:SCANNER-HTTP-CVE_2019_10098_DETECT	*EXPLOIT*
    	KS:SCANNER-HTTP-CVE_2019_10092_DETECT	6.1	https://vulners.com/kittysploit/KS:SCANNER-HTTP-CVE_2019_10092_DETECT	*EXPLOIT*
    	KS:SCANNER-HTTP-CVE_2016_4975_DETECT	6.1	https://vulners.com/kittysploit/KS:SCANNER-HTTP-CVE_2016_4975_DETECT	*EXPLOIT*
    	HTTPD:E3E8BE7E36621C4506552BA051ECC3C8	6.1	https://vulners.com/httpd/HTTPD:E3E8BE7E36621C4506552BA051ECC3C8
    	HTTPD:8DF9389A321028B4475CE2E9B5BFC7A6	6.1	https://vulners.com/httpd/HTTPD:8DF9389A321028B4475CE2E9B5BFC7A6
    	HTTPD:5FF2D6B51D8115FFCB653949D8D36345	6.1	https://vulners.com/httpd/HTTPD:5FF2D6B51D8115FFCB653949D8D36345
    	HTTPD:503FD99BD66D7A2A870F8608BC17CE57	6.1	https://vulners.com/httpd/HTTPD:503FD99BD66D7A2A870F8608BC17CE57
    	EDB-ID:47689	6.1	https://vulners.com/exploitdb/EDB-ID:47689	*EXPLOIT*
    	EDB-ID:47688	6.1	https://vulners.com/exploitdb/EDB-ID:47688	*EXPLOIT*
    	CVE-2026-29170	6.1	https://vulners.com/cve/CVE-2026-29170
    	CVE-2020-1927	6.1	https://vulners.com/cve/CVE-2020-1927
    	CVE-2019-10098	6.1	https://vulners.com/cve/CVE-2019-10098
    	CVE-2019-10092	6.1	https://vulners.com/cve/CVE-2019-10092
    	CVE-2016-4975	6.1	https://vulners.com/cve/CVE-2016-4975
    	CNVD-2020-21904	6.1	https://vulners.com/cnvd/CNVD-2020-21904
    	CNVD-2018-15542	6.1	https://vulners.com/cnvd/CNVD-2018-15542
    	CAB023BA-58A3-5C35-BF97-F9C43133DB5E	6.1	https://vulners.com/gitee/CAB023BA-58A3-5C35-BF97-F9C43133DB5E	*EXPLOIT*
    	4013EC74-B3C1-5D95-938A-54197A58586D	6.1	https://vulners.com/githubexploit/4013EC74-B3C1-5D95-938A-54197A58586D	*EXPLOIT*
    	MEND:CVE-2026-135118	6.0	https://vulners.com/mend/MEND:CVE-2026-135118
    	HTTPD:5C83890838E7C6903630B41EC3F2540D	5.9	https://vulners.com/httpd/HTTPD:5C83890838E7C6903630B41EC3F2540D
    	CVE-2018-1302	5.9	https://vulners.com/cve/CVE-2018-1302
    	CVE-2018-1301	5.9	https://vulners.com/cve/CVE-2018-1301
    	CNVD-2018-06536	5.9	https://vulners.com/cnvd/CNVD-2018-06536
    	CNVD-2018-06535	5.9	https://vulners.com/cnvd/CNVD-2018-06535
    	1337DAY-ID-33577	5.8	https://vulners.com/zdt/1337DAY-ID-33577	*EXPLOIT*
    	HTTPD:B900BFA5C32A54AB9D565F59C8AC1D05	5.5	https://vulners.com/httpd/HTTPD:B900BFA5C32A54AB9D565F59C8AC1D05
    	CVE-2026-44119	5.5	https://vulners.com/cve/CVE-2026-44119
    	CVE-2020-13938	5.5	https://vulners.com/cve/CVE-2020-13938
    	CNVD-2021-44765	5.5	https://vulners.com/cnvd/CNVD-2021-44765
    	MEND:CVE-2025-66200	5.4	https://vulners.com/mend/MEND:CVE-2025-66200
    	CVE-2025-66200	5.4	https://vulners.com/cve/CVE-2025-66200
    	CNVD-2025-30835	5.4	https://vulners.com/cnvd/CNVD-2025-30835
    	MEND:CVE-2026-42528	5.3	https://vulners.com/mend/MEND:CVE-2026-42528
    	HTTPD:FCCF5DB14D66FA54B47C34D9680C0335	5.3	https://vulners.com/httpd/HTTPD:FCCF5DB14D66FA54B47C34D9680C0335
    	HTTPD:EB26BC6B6E566C865F53A311FC1A6744	5.3	https://vulners.com/httpd/HTTPD:EB26BC6B6E566C865F53A311FC1A6744
    	HTTPD:BAAB4065D254D64A717E8A5C847C7BCA	5.3	https://vulners.com/httpd/HTTPD:BAAB4065D254D64A717E8A5C847C7BCA
    	HTTPD:8806CE4EFAA6A567C7FAD62778B6A46F	5.3	https://vulners.com/httpd/HTTPD:8806CE4EFAA6A567C7FAD62778B6A46F
    	HTTPD:85F5649E5C2D697DCF21420D622C618E	5.3	https://vulners.com/httpd/HTTPD:85F5649E5C2D697DCF21420D622C618E
    	HTTPD:5C8B0394DE17D1C29719B16CE00F475D	5.3	https://vulners.com/httpd/HTTPD:5C8B0394DE17D1C29719B16CE00F475D
    	HTTPD:25716876F18D7575B7A8778A4476ED9E	5.3	https://vulners.com/httpd/HTTPD:25716876F18D7575B7A8778A4476ED9E
    	CVE-2026-79768	5.3	https://vulners.com/cve/CVE-2026-79768
    	CVE-2026-58415	5.3	https://vulners.com/cve/CVE-2026-58415
    	CVE-2026-34032	5.3	https://vulners.com/cve/CVE-2026-34032
    	CVE-2026-33857	5.3	https://vulners.com/cve/CVE-2026-33857
    	CVE-2026-33007	5.3	https://vulners.com/cve/CVE-2026-33007
    	CVE-2022-37436	5.3	https://vulners.com/cve/CVE-2022-37436
    	CVE-2022-28614	5.3	https://vulners.com/cve/CVE-2022-28614
    	CVE-2022-28330	5.3	https://vulners.com/cve/CVE-2022-28330
    	CVE-2020-1934	5.3	https://vulners.com/cve/CVE-2020-1934
    	CVE-2020-11985	5.3	https://vulners.com/cve/CVE-2020-11985
    	CVE-2019-17567	5.3	https://vulners.com/cve/CVE-2019-17567
    	CVE-2019-0220	5.3	https://vulners.com/cve/CVE-2019-0220
    	CVE-2018-1283	5.3	https://vulners.com/cve/CVE-2018-1283
    	CNVD-2023-30859	5.3	https://vulners.com/cnvd/CNVD-2023-30859
    	CNVD-2022-53582	5.3	https://vulners.com/cnvd/CNVD-2022-53582
    	CNVD-2022-51059	5.3	https://vulners.com/cnvd/CNVD-2022-51059
    	CNVD-2021-44766	5.3	https://vulners.com/cnvd/CNVD-2021-44766
    	CNVD-2020-46278	5.3	https://vulners.com/cnvd/CNVD-2020-46278
    	CNVD-2020-29872	5.3	https://vulners.com/cnvd/CNVD-2020-29872
    	CNVD-2019-08941	5.3	https://vulners.com/cnvd/CNVD-2019-08941
    	SSV:96537	5.0	https://vulners.com/seebug/SSV:96537	*EXPLOIT*
    	HTTPD:F8C8FF58A7154D4AEB884460782E6943	5.0	https://vulners.com/httpd/HTTPD:F8C8FF58A7154D4AEB884460782E6943
    	HTTPD:EA40955F0C4A208F0F1841F397D60CF3	5.0	https://vulners.com/httpd/HTTPD:EA40955F0C4A208F0F1841F397D60CF3
    	HTTPD:E07AEA8765BD0F6E15AAD496A2714564	5.0	https://vulners.com/httpd/HTTPD:E07AEA8765BD0F6E15AAD496A2714564
    	HTTPD:A158A6C24B676357DB136BEF8DE76E9B	5.0	https://vulners.com/httpd/HTTPD:A158A6C24B676357DB136BEF8DE76E9B
    	HTTPD:867B7FEBC94AAFD9542C6BE363C3D8A3	5.0	https://vulners.com/httpd/HTTPD:867B7FEBC94AAFD9542C6BE363C3D8A3
    	HTTPD:37A2DAF62C74FA5777EC2F97F085C496	5.0	https://vulners.com/httpd/HTTPD:37A2DAF62C74FA5777EC2F97F085C496
    	HTTPD:3353898BFE39BBDF8391739FC2DDB5B1	5.0	https://vulners.com/httpd/HTTPD:3353898BFE39BBDF8391739FC2DDB5B1
    	HTTPD:30E31E412AB4505FEE1161AB62A2E9AD	5.0	https://vulners.com/httpd/HTTPD:30E31E412AB4505FEE1161AB62A2E9AD
    	EXPLOITPACK:DAED9B9E8D259B28BF72FC7FDC4755A7	5.0	https://vulners.com/exploitpack/EXPLOITPACK:DAED9B9E8D259B28BF72FC7FDC4755A7	*EXPLOIT*
    	EXPLOITPACK:C8C256BE0BFF5FE1C0405CB0AA9C075D	5.0	https://vulners.com/exploitpack/EXPLOITPACK:C8C256BE0BFF5FE1C0405CB0AA9C075D	*EXPLOIT*
    	CVE-2015-3183	5.0	https://vulners.com/cve/CVE-2015-3183
    	CVE-2015-0228	5.0	https://vulners.com/cve/CVE-2015-0228
    	CVE-2014-3581	5.0	https://vulners.com/cve/CVE-2014-3581
    	CVE-2014-3523	5.0	https://vulners.com/cve/CVE-2014-3523
    	CVE-2014-0231	5.0	https://vulners.com/cve/CVE-2014-0231
    	CVE-2014-0098	5.0	https://vulners.com/cve/CVE-2014-0098
    	CVE-2013-6438	5.0	https://vulners.com/cve/CVE-2013-6438
    	CVE-2013-5704	5.0	https://vulners.com/cve/CVE-2013-5704
    	CNVD-2015-01691	5.0	https://vulners.com/cnvd/CNVD-2015-01691
    	1337DAY-ID-28573	5.0	https://vulners.com/zdt/1337DAY-ID-28573	*EXPLOIT*
    	1337DAY-ID-26574	5.0	https://vulners.com/zdt/1337DAY-ID-26574	*EXPLOIT*
    	EA6ADD14-D80B-5DC2-9991-1F9663E2D09F	4.8	https://vulners.com/githubexploit/EA6ADD14-D80B-5DC2-9991-1F9663E2D09F	*EXPLOIT*
    	CVE-2026-33006	4.8	https://vulners.com/cve/CVE-2026-33006
    	SSV:87152	4.3	https://vulners.com/seebug/SSV:87152	*EXPLOIT*
    	PACKETSTORM:127563	4.3	https://vulners.com/packetstorm/PACKETSTORM:127563	*EXPLOIT*
    	HTTPD:C42F64A6857578ED72E18211FDE568E0	4.3	https://vulners.com/httpd/HTTPD:C42F64A6857578ED72E18211FDE568E0
    	HTTPD:883E996A34F70F5DF670D81697321AAB	4.3	https://vulners.com/httpd/HTTPD:883E996A34F70F5DF670D81697321AAB
    	HTTPD:7BB4E1B5FF441B7BE1E27DCB50A9280A	4.3	https://vulners.com/httpd/HTTPD:7BB4E1B5FF441B7BE1E27DCB50A9280A
    	HTTPD:45932C372ED0E0588A3AE5126126F55B	4.3	https://vulners.com/httpd/HTTPD:45932C372ED0E0588A3AE5126126F55B
    	CVE-2026-42528	4.3	https://vulners.com/cve/CVE-2026-42528
    	CVE-2016-8612	4.3	https://vulners.com/cve/CVE-2016-8612
    	CVE-2015-3185	4.3	https://vulners.com/cve/CVE-2015-3185
    	CVE-2014-8109	4.3	https://vulners.com/cve/CVE-2014-8109
    	CVE-2014-0118	4.3	https://vulners.com/cve/CVE-2014-0118
    	CVE-2014-0117	4.3	https://vulners.com/cve/CVE-2014-0117
    	1337DAY-ID-33575	4.3	https://vulners.com/zdt/1337DAY-ID-33575	*EXPLOIT*
    	CVE-2026-42356	3.7	https://vulners.com/cve/CVE-2026-42356
    	CDF59E85-8B42-5073-A637-B11580C962DE	3.7	https://vulners.com/githubexploit/CDF59E85-8B42-5073-A637-B11580C962DE	*EXPLOIT*
    	PACKETSTORM:140265	0.0	https://vulners.com/packetstorm/PACKETSTORM:140265	*EXPLOIT*
    	GHSA-XM48-VPF9-PGMX	0.0	https://vulners.com/github/GHSA-XM48-VPF9-PGMX </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-sql-injection </td>
<td colspan="6"><pre>
  Possible sqli for queries:
    http://192.168.56.253:80/?C=N%3BO%3DD%27%20OR%20sqlspider
    http://192.168.56.253:80/?C=M%3BO%3DA%27%20OR%20sqlspider
    http://192.168.56.253:80/?C=S%3BO%3DA%27%20OR%20sqlspider
    http://192.168.56.253:80/?C=D%3BO%3DA%27%20OR%20sqlspider
 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-csrf </td>
<td colspan="6"><pre>
Spidering limited to: maxdepth=3; maxpagecount=20; withinhost=192.168.56.253
  Found the following possible CSRF vulnerabilities: 
    
    Path: http://192.168.56.253:80/payroll_app.php
    Form id: 
    Form action: 
    
    Path: http://192.168.56.253:80/drupal/
    Form id: user-login-form
    Form action: /drupal/?q=node&amp;destination=node
    
    Path: http://192.168.56.253:80/chat/
    Form id: name
    Form action: index.php
 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-enum </td>
<td colspan="6"><pre>
  /: Root directory w/ listing on 'apache/2.4.7 (ubuntu)'
  /phpmyadmin/: phpMyAdmin
  /uploads/: Potentially interesting directory w/ listing on 'apache/2.4.7 (ubuntu)'
 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-slowloris-check </td>
<td colspan="6"><pre>
  VULNERABLE:
  Slowloris DOS attack
    State: LIKELY VULNERABLE
    IDs:  CVE:CVE-2007-6750
      Slowloris tries to keep many connections to the target web server open and hold
      them open as long as possible.  It accomplishes this by opening connections to
      the target web server and sending a partial request. By doing so, it starves
      the http server's resources causing Denial Of Service.
      
    Disclosure date: 2009-09-17
    References:
      https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2007-6750
      http://ha.ckers.org/slowloris/
 </pre></td>
</tr>
<tr class="open">
<td>445</td>
<td>tcp</td>
<td>open</td>
<td>netbios-ssn </td>
<td>syn-ack</td>
<td>Samba smbd </td>
<td>3.X - 4.X </td>
<td>workgroup: WORKGROUP </td>
</tr>
<tr class="open">
<td>631</td>
<td>tcp</td>
<td>open</td>
<td>ipp </td>
<td>syn-ack</td>
<td>CUPS </td>
<td>1.7 </td>
<td> </td>
</tr>
<tr class="script">
<td></td>
<td>http-aspnet-debug </td>
<td colspan="6"><pre>ERROR: Script execution failed (use -d to debug) </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-slowloris-check </td>
<td colspan="6"><pre>
  VULNERABLE:
  Slowloris DOS attack
    State: LIKELY VULNERABLE
    IDs:  CVE:CVE-2007-6750
      Slowloris tries to keep many connections to the target web server open and hold
      them open as long as possible.  It accomplishes this by opening connections to
      the target web server and sending a partial request. By doing so, it starves
      the http server's resources causing Denial Of Service.
      
    Disclosure date: 2009-09-17
    References:
      https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2007-6750
      http://ha.ckers.org/slowloris/
 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>vulners </td>
<td colspan="6"><pre>
  cpe:/a:apple:cups:1.7: 
    	CVE-2012-6094	9.8	https://vulners.com/cve/CVE-2012-6094
    	CVE-2014-5031	5.0	https://vulners.com/cve/CVE-2014-5031
    	CVE-2014-2856	4.3	https://vulners.com/cve/CVE-2014-2856
    	CVE-2014-5030	1.9	https://vulners.com/cve/CVE-2014-5030
    	CVE-2014-3537	1.2	https://vulners.com/cve/CVE-2014-3537
    	CVE-2013-6891	1.2	https://vulners.com/cve/CVE-2013-6891 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-server-header </td>
<td colspan="6"><pre>CUPS/1.7 IPP/2.1 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-enum </td>
<td colspan="6"><pre>
  /admin.php: Possible admin folder
  /admin/: Possible admin folder
  /admin/admin/: Possible admin folder
  /administrator/: Possible admin folder
  /adminarea/: Possible admin folder
  /adminLogin/: Possible admin folder
  /admin_area/: Possible admin folder
  /administratorlogin/: Possible admin folder
  /admin/account.php: Possible admin folder
  /admin/index.php: Possible admin folder
  /admin/login.php: Possible admin folder
  /admin/admin.php: Possible admin folder
  /admin_area/admin.php: Possible admin folder
  /admin_area/login.php: Possible admin folder
  /admin/index.html: Possible admin folder
  /admin/login.html: Possible admin folder
  /admin/admin.html: Possible admin folder
  /admin_area/index.php: Possible admin folder
  /admin/home.php: Possible admin folder
  /admin_area/login.html: Possible admin folder
  /admin_area/index.html: Possible admin folder
  /admin/controlpanel.php: Possible admin folder
  /admincp/: Possible admin folder
  /admincp/index.asp: Possible admin folder
  /admincp/index.html: Possible admin folder
  /admincp/login.php: Possible admin folder
  /admin/account.html: Possible admin folder
  /adminpanel.html: Possible admin folder
  /admin/admin_login.html: Possible admin folder
  /admin_login.html: Possible admin folder
  /admin/cp.php: Possible admin folder
  /administrator/index.php: Possible admin folder
  /administrator/login.php: Possible admin folder
  /admin/admin_login.php: Possible admin folder
  /admin_login.php: Possible admin folder
  /administrator/account.php: Possible admin folder
  /administrator.php: Possible admin folder
  /admin_area/admin.html: Possible admin folder
  /admin/admin-login.php: Possible admin folder
  /admin-login.php: Possible admin folder
  /admin/home.html: Possible admin folder
  /admin/admin-login.html: Possible admin folder
  /admin-login.html: Possible admin folder
  /admincontrol.php: Possible admin folder
  /admin/adminLogin.html: Possible admin folder
  /adminLogin.html: Possible admin folder
  /adminarea/index.html: Possible admin folder
  /adminarea/admin.html: Possible admin folder
  /admin/controlpanel.html: Possible admin folder
  /admin.html: Possible admin folder
  /admin/cp.html: Possible admin folder
  /adminpanel.php: Possible admin folder
  /administrator/index.html: Possible admin folder
  /administrator/login.html: Possible admin folder
  /administrator/account.html: Possible admin folder
  /administrator.html: Possible admin folder
  /adminarea/login.html: Possible admin folder
  /admincontrol/login.html: Possible admin folder
  /admincontrol.html: Possible admin folder
  /adminLogin.php: Possible admin folder
  /admin/adminLogin.php: Possible admin folder
  /adminarea/index.php: Possible admin folder
  /adminarea/admin.php: Possible admin folder
  /adminarea/login.php: Possible admin folder
  /admincontrol/login.php: Possible admin folder
  /admin2.php: Possible admin folder
  /admin2/login.php: Possible admin folder
  /admin2/index.php: Possible admin folder
  /administratorlogin.php: Possible admin folder
  /admin/account.cfm: Possible admin folder
  /admin/index.cfm: Possible admin folder
  /admin/login.cfm: Possible admin folder
  /admin/admin.cfm: Possible admin folder
  /admin.cfm: Possible admin folder
  /admin/admin_login.cfm: Possible admin folder
  /admin_login.cfm: Possible admin folder
  /adminpanel.cfm: Possible admin folder
  /admin/controlpanel.cfm: Possible admin folder
  /admincontrol.cfm: Possible admin folder
  /admin/cp.cfm: Possible admin folder
  /admincp/index.cfm: Possible admin folder
  /admincp/login.cfm: Possible admin folder
  /admin_area/admin.cfm: Possible admin folder
  /admin_area/login.cfm: Possible admin folder
  /administrator/login.cfm: Possible admin folder
  /administratorlogin.cfm: Possible admin folder
  /administrator.cfm: Possible admin folder
  /administrator/account.cfm: Possible admin folder
  /adminLogin.cfm: Possible admin folder
  /admin2/index.cfm: Possible admin folder
  /admin_area/index.cfm: Possible admin folder
  /admin2/login.cfm: Possible admin folder
  /admincontrol/login.cfm: Possible admin folder
  /administrator/index.cfm: Possible admin folder
  /adminarea/login.cfm: Possible admin folder
  /adminarea/admin.cfm: Possible admin folder
  /adminarea/index.cfm: Possible admin folder
  /admin/adminLogin.cfm: Possible admin folder
  /admin-login.cfm: Possible admin folder
  /admin/admin-login.cfm: Possible admin folder
  /admin/home.cfm: Possible admin folder
  /admin/account.asp: Possible admin folder
  /admin/index.asp: Possible admin folder
  /admin/login.asp: Possible admin folder
  /admin/admin.asp: Possible admin folder
  /admin_area/admin.asp: Possible admin folder
  /admin_area/login.asp: Possible admin folder
  /admin_area/index.asp: Possible admin folder
  /admin/home.asp: Possible admin folder
  /admin/controlpanel.asp: Possible admin folder
  /admin.asp: Possible admin folder
  /admin/admin-login.asp: Possible admin folder
  /admin-login.asp: Possible admin folder
  /admin/cp.asp: Possible admin folder
  /administrator/account.asp: Possible admin folder
  /administrator.asp: Possible admin folder
  /administrator/login.asp: Possible admin folder
  /admincp/login.asp: Possible admin folder
  /admincontrol.asp: Possible admin folder
  /adminpanel.asp: Possible admin folder
  /admin/admin_login.asp: Possible admin folder
  /admin_login.asp: Possible admin folder
  /adminLogin.asp: Possible admin folder
  /admin/adminLogin.asp: Possible admin folder
  /adminarea/index.asp: Possible admin folder
  /adminarea/admin.asp: Possible admin folder
  /adminarea/login.asp: Possible admin folder
  /administrator/index.asp: Possible admin folder
  /admincontrol/login.asp: Possible admin folder
  /admin2.asp: Possible admin folder
  /admin2/login.asp: Possible admin folder
  /admin2/index.asp: Possible admin folder
  /administratorlogin.asp: Possible admin folder
  /admin/account.aspx: Possible admin folder
  /admin/index.aspx: Possible admin folder
  /admin/login.aspx: Possible admin folder
  /admin/admin.aspx: Possible admin folder
  /admin_area/admin.aspx: Possible admin folder
  /admin_area/login.aspx: Possible admin folder
  /admin_area/index.aspx: Possible admin folder
  /admin/home.aspx: Possible admin folder
  /admin/controlpanel.aspx: Possible admin folder
  /admin.aspx: Possible admin folder
  /admin/admin-login.aspx: Possible admin folder
  /admin-login.aspx: Possible admin folder
  /admin/cp.aspx: Possible admin folder
  /administrator/account.aspx: Possible admin folder
  /administrator.aspx: Possible admin folder
  /administrator/login.aspx: Possible admin folder
  /admincp/index.aspx: Possible admin folder
  /admincp/login.aspx: Possible admin folder
  /admincontrol.aspx: Possible admin folder
  /adminpanel.aspx: Possible admin folder
  /admin/admin_login.aspx: Possible admin folder
  /admin_login.aspx: Possible admin folder
  /adminLogin.aspx: Possible admin folder
  /admin/adminLogin.aspx: Possible admin folder
  /adminarea/index.aspx: Possible admin folder
  /adminarea/admin.aspx: Possible admin folder
  /adminarea/login.aspx: Possible admin folder
  /administrator/index.aspx: Possible admin folder
  /admincontrol/login.aspx: Possible admin folder
  /admin2.aspx: Possible admin folder
  /admin2/login.aspx: Possible admin folder
  /admin2/index.aspx: Possible admin folder
  /administratorlogin.aspx: Possible admin folder
  /admin/index.jsp: Possible admin folder
  /admin/login.jsp: Possible admin folder
  /admin/admin.jsp: Possible admin folder
  /admin_area/admin.jsp: Possible admin folder
  /admin_area/login.jsp: Possible admin folder
  /admin_area/index.jsp: Possible admin folder
  /admin/home.jsp: Possible admin folder
  /admin/controlpanel.jsp: Possible admin folder
  /admin.jsp: Possible admin folder
  /admin/admin-login.jsp: Possible admin folder
  /admin-login.jsp: Possible admin folder
  /admin/cp.jsp: Possible admin folder
  /administrator/account.jsp: Possible admin folder
  /administrator.jsp: Possible admin folder
  /administrator/login.jsp: Possible admin folder
  /admincp/index.jsp: Possible admin folder
  /admincp/login.jsp: Possible admin folder
  /admincontrol.jsp: Possible admin folder
  /admin/account.jsp: Possible admin folder
  /adminpanel.jsp: Possible admin folder
  /admin/admin_login.jsp: Possible admin folder
  /admin_login.jsp: Possible admin folder
  /adminLogin.jsp: Possible admin folder
  /admin/adminLogin.jsp: Possible admin folder
  /adminarea/index.jsp: Possible admin folder
  /adminarea/admin.jsp: Possible admin folder
  /adminarea/login.jsp: Possible admin folder
  /administrator/index.jsp: Possible admin folder
  /admincontrol/login.jsp: Possible admin folder
  /admin2.jsp: Possible admin folder
  /admin2/login.jsp: Possible admin folder
  /admin2/index.jsp: Possible admin folder
  /administratorlogin.jsp: Possible admin folder
  /admin1.php: Possible admin folder
  /administr8.asp: Possible admin folder
  /administr8.php: Possible admin folder
  /administr8.jsp: Possible admin folder
  /administr8.aspx: Possible admin folder
  /administr8.cfm: Possible admin folder
  /administr8/: Possible admin folder
  /administer/: Possible admin folder
  /administracao.php: Possible admin folder
  /administracao.asp: Possible admin folder
  /administracao.aspx: Possible admin folder
  /administracao.cfm: Possible admin folder
  /administracao.jsp: Possible admin folder
  /administracion.php: Possible admin folder
  /administracion.asp: Possible admin folder
  /administracion.aspx: Possible admin folder
  /administracion.jsp: Possible admin folder
  /administracion.cfm: Possible admin folder
  /administrators/: Possible admin folder
  /adminpro/: Possible admin folder
  /admins/: Possible admin folder
  /admins.cfm: Possible admin folder
  /admins.php: Possible admin folder
  /admins.jsp: Possible admin folder
  /admins.asp: Possible admin folder
  /admins.aspx: Possible admin folder
  /administracion-sistema/: Possible admin folder
  /admin108/: Possible admin folder
  /admin_cp.asp: Possible admin folder
  /admin/backup/: Possible backup
  /admin/download/backup.sql: Possible database backup
  /robots.txt: Robots file
  /admin/upload.php: Admin File Upload
  /admin/CiscoAdmin.jhtml: Cisco Collaboration Server
  /admin-console/: JBoss Console
  /admin4.nsf: Lotus Domino
  /admin5.nsf: Lotus Domino
  /admin.nsf: Lotus Domino
  /administrator/wp-login.php: Wordpress login page.
  /admin/libraries/ajaxfilemanager/ajaxfilemanager.php: Log1 CMS
  /admin/view/javascript/fckeditor/editor/filemanager/connectors/test.html: OpenCart/FCKeditor File upload
  /admin/includes/tiny_mce/plugins/tinybrowser/upload.php: CompactCMS or B-Hind CMS/FCKeditor File upload
  /admin/includes/FCKeditor/editor/filemanager/upload/test.html: ASP Simple Blog / FCKeditor File Upload
  /admin/jscript/upload.php: Lizard Cart/Remote File upload
  /admin/jscript/upload.html: Lizard Cart/Remote File upload
  /admin/jscript/upload.pl: Lizard Cart/Remote File upload
  /admin/jscript/upload.asp: Lizard Cart/Remote File upload
  /admin/environment.xml: Moodle files
  /classes/: Potentially interesting folder
  /es/: Potentially interesting folder
  /helpdesk/: Potentially interesting folder
  /help/: Potentially interesting folder
  /printers/: Potentially interesting folder
 </pre></td>
</tr>
<tr class="open">
<td>3306</td>
<td>tcp</td>
<td>open</td>
<td>mysql </td>
<td>syn-ack</td>
<td>MySQL </td>
<td> </td>
<td>unauthorized </td>
</tr>
<tr class="open">
<td>3500</td>
<td>tcp</td>
<td>open</td>
<td>http </td>
<td>syn-ack</td>
<td>WEBrick httpd </td>
<td>1.3.1 </td>
<td>Ruby 2.3.8 (2018-10-18) </td>
</tr>
<tr class="script">
<td></td>
<td>vulners </td>
<td colspan="6"><pre>
  cpe:/a:ruby-lang:ruby:2.3.8: 
    	CVE-2017-9225	9.8	https://vulners.com/cve/CVE-2017-9225
    	CNVD-2017-09870	9.8	https://vulners.com/cnvd/CNVD-2017-09870
    	CNVD-2017-34705	9.1	https://vulners.com/cnvd/CNVD-2017-34705
    	CVE-2022-28739	7.5	https://vulners.com/cve/CVE-2022-28739
    	CVE-2021-41819	7.5	https://vulners.com/cve/CVE-2021-41819
    	CVE-2021-28966	7.5	https://vulners.com/cve/CVE-2021-28966
    	CVE-2021-28965	7.5	https://vulners.com/cve/CVE-2021-28965
    	CVE-2020-25613	7.5	https://vulners.com/cve/CVE-2020-25613
    	CVE-2017-9229	7.5	https://vulners.com/cve/CVE-2017-9229
    	CVE-2026-132825	7.4	https://vulners.com/cve/CVE-2026-132825
    	AE61850C-25CC-5A0B-99A0-BCFE3AA35B2B	7.4	https://vulners.com/githubexploit/AE61850C-25CC-5A0B-99A0-BCFE3AA35B2B	*EXPLOIT*
    	8AD46C9D-1B69-52FE-AE8D-20432B1D427C	7.4	https://vulners.com/githubexploit/8AD46C9D-1B69-52FE-AE8D-20432B1D427C	*EXPLOIT*
    	49EAC255-18B0-5E12-AA79-F8DAB11831ED	7.4	https://vulners.com/githubexploit/49EAC255-18B0-5E12-AA79-F8DAB11831ED	*EXPLOIT*
    	495515F3-3CFB-5C4D-A11D-105404670679	7.4	https://vulners.com/githubexploit/495515F3-3CFB-5C4D-A11D-105404670679	*EXPLOIT*
    	02317D4B-3B20-57B1-804A-6519BC34491E	7.4	https://vulners.com/githubexploit/02317D4B-3B20-57B1-804A-6519BC34491E	*EXPLOIT*
    	CVE-2020-8130	6.9	https://vulners.com/cve/CVE-2020-8130
    	CVE-2015-9096	6.1	https://vulners.com/cve/CVE-2015-9096
    	CVE-2021-31810	5.8	https://vulners.com/cve/CVE-2021-31810
    	CVE-2023-28756	5.3	https://vulners.com/cve/CVE-2023-28756 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-csrf </td>
<td colspan="6"><pre>Couldn't find any CSRF vulnerabilities. </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-slowloris-check </td>
<td colspan="6"><pre>
  VULNERABLE:
  Slowloris DOS attack
    State: LIKELY VULNERABLE
    IDs:  CVE:CVE-2007-6750
      Slowloris tries to keep many connections to the target web server open and hold
      them open as long as possible.  It accomplishes this by opening connections to
      the target web server and sending a partial request. By doing so, it starves
      the http server's resources causing Denial Of Service.
      
    Disclosure date: 2009-09-17
    References:
      https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2007-6750
      http://ha.ckers.org/slowloris/
 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-enum </td>
<td colspan="6"><pre>
  /robots.txt: Robots file
  /readme.html: Interesting, a readme.
 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-server-header </td>
<td colspan="6"><pre>WEBrick/1.3.1 (Ruby/2.3.8/2018-10-18) </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-stored-xss </td>
<td colspan="6"><pre>Couldn't find any stored XSS vulnerabilities. </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-dombased-xss </td>
<td colspan="6"><pre>Couldn't find any DOM based XSS. </pre></td>
</tr>
<tr class="open">
<td>6697</td>
<td>tcp</td>
<td>open</td>
<td>irc </td>
<td>syn-ack</td>
<td>UnrealIRCd </td>
<td> </td>
<td> </td>
</tr>
<tr class="script">
<td></td>
<td>irc-botnet-channels </td>
<td colspan="6"><pre>
  ERROR: EOF
 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>ssl-ccs-injection </td>
<td colspan="6"><pre>No reply from server (TIMEOUT) </pre></td>
</tr>
<tr class="open">
<td>8080</td>
<td>tcp</td>
<td>open</td>
<td>http </td>
<td>syn-ack</td>
<td>Jetty </td>
<td>8.1.7.v20120910 </td>
<td> </td>
</tr>
<tr class="script">
<td></td>
<td>http-stored-xss </td>
<td colspan="6"><pre>Couldn't find any stored XSS vulnerabilities. </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-server-header </td>
<td colspan="6"><pre>Jetty(8.1.7.v20120910) </pre></td>
</tr>
<tr class="script">
<td></td>
<td>vulners </td>
<td colspan="6"><pre>
  Jetty 8.1.7.v20120910: 
    	AB55E109-1A71-52E8-B6CC-06377E6C6713	10.0	https://vulners.com/githubexploit/AB55E109-1A71-52E8-B6CC-06377E6C6713	*EXPLOIT*
    	CVE-2017-7658	9.8	https://vulners.com/cve/CVE-2017-7658
    	CVE-2017-7657	9.8	https://vulners.com/cve/CVE-2017-7657
    	CNVD-2021-28268	9.8	https://vulners.com/cnvd/CNVD-2021-28268
    	CNVD-2018-13888	9.8	https://vulners.com/cnvd/CNVD-2018-13888
    	CVE-2018-12538	8.8	https://vulners.com/cve/CVE-2018-12538
    	3F71F065-66D4-541F-A813-9F1A2F2B1D91	8.8	https://vulners.com/githubexploit/3F71F065-66D4-541F-A813-9F1A2F2B1D91	*EXPLOIT*
    	DF041B2B-2DA7-5262-AABE-9EBD2D535041	7.8	https://vulners.com/githubexploit/DF041B2B-2DA7-5262-AABE-9EBD2D535041	*EXPLOIT*
    	CVE-2021-28165	7.8	https://vulners.com/cve/CVE-2021-28165
    	CNVD-2021-25683	7.8	https://vulners.com/cnvd/CNVD-2021-25683
    	PACKETSTORM:247376	7.5	https://vulners.com/packetstorm/PACKETSTORM:247376	*EXPLOIT*
    	PACKETSTORM:212872	7.5	https://vulners.com/packetstorm/PACKETSTORM:212872	*EXPLOIT*
    	PACKETSTORM:211124	7.5	https://vulners.com/packetstorm/PACKETSTORM:211124	*EXPLOIT*
    	F94D5BB8-9B74-5F23-B7A1-600FDAA168CD	7.5	https://vulners.com/githubexploit/F94D5BB8-9B74-5F23-B7A1-600FDAA168CD	*EXPLOIT*
    	EDB-ID:52426	7.5	https://vulners.com/exploitdb/EDB-ID:52426	*EXPLOIT*
    	E5C174E5-D6E8-56E0-8403-D287DE52EB3F	7.5	https://vulners.com/githubexploit/E5C174E5-D6E8-56E0-8403-D287DE52EB3F	*EXPLOIT*
    	E0817F76-5B95-518C-8553-8A32BCC99359	7.5	https://vulners.com/githubexploit/E0817F76-5B95-518C-8553-8A32BCC99359	*EXPLOIT*
    	DB80127E-F84E-5262-9A3A-D8364D70A7D5	7.5	https://vulners.com/sploithound/DB80127E-F84E-5262-9A3A-D8364D70A7D5	*EXPLOIT*
    	D228B59B-465A-509D-A681-012DB9348698	7.5	https://vulners.com/githubexploit/D228B59B-465A-509D-A681-012DB9348698	*EXPLOIT*
    	CVE-2023-44487	7.5	https://vulners.com/cve/CVE-2023-44487
    	CVE-2022-2191	7.5	https://vulners.com/cve/CVE-2022-2191
    	CVE-2022-2048	7.5	https://vulners.com/cve/CVE-2022-2048
    	CVE-2018-12545	7.5	https://vulners.com/cve/CVE-2018-12545
    	CVE-2017-9735	7.5	https://vulners.com/cve/CVE-2017-9735
    	CVE-2017-7656	7.5	https://vulners.com/cve/CVE-2017-7656
    	CNVD-2018-23743	7.5	https://vulners.com/cnvd/CNVD-2018-23743
    	BD3652A9-D066-57BA-9943-4E34970463B9	7.5	https://vulners.com/githubexploit/BD3652A9-D066-57BA-9943-4E34970463B9	*EXPLOIT*
    	B0208442-6E17-5772-B12D-B5BE30FA5540	7.5	https://vulners.com/githubexploit/B0208442-6E17-5772-B12D-B5BE30FA5540	*EXPLOIT*
    	A66531EB-3C47-5C56-B8A6-E04B54E9D656	7.5	https://vulners.com/githubexploit/A66531EB-3C47-5C56-B8A6-E04B54E9D656	*EXPLOIT*
    	9814661A-35A4-5DB7-BB25-A1040F365C81	7.5	https://vulners.com/githubexploit/9814661A-35A4-5DB7-BB25-A1040F365C81	*EXPLOIT*
    	8132DEBA-6222-5A32-84DE-B97EF48D0F99	7.5	https://vulners.com/githubexploit/8132DEBA-6222-5A32-84DE-B97EF48D0F99	*EXPLOIT*
    	7C6FD510-4E4C-564E-ADDC-8BC362BE504C	7.5	https://vulners.com/githubexploit/7C6FD510-4E4C-564E-ADDC-8BC362BE504C	*EXPLOIT*
    	655C7598-5AF5-5EC5-9279-2F11BE03A310	7.5	https://vulners.com/githubexploit/655C7598-5AF5-5EC5-9279-2F11BE03A310	*EXPLOIT*
    	4F6A4973-5B5F-5C74-A397-E0D50D5C463B	7.5	https://vulners.com/githubexploit/4F6A4973-5B5F-5C74-A397-E0D50D5C463B	*EXPLOIT*
    	40879618-C556-547C-8769-9E63E83D0B55	7.5	https://vulners.com/githubexploit/40879618-C556-547C-8769-9E63E83D0B55	*EXPLOIT*
    	3C5CB3A8-939D-5A76-A4A2-D99026CB82D9	7.5	https://vulners.com/githubexploit/3C5CB3A8-939D-5A76-A4A2-D99026CB82D9	*EXPLOIT*
    	1F6E0709-DA03-564E-925F-3177657C053E	7.5	https://vulners.com/githubexploit/1F6E0709-DA03-564E-925F-3177657C053E	*EXPLOIT*
    	1C08D31D-AA5F-5319-B3F7-D0A3694E91F6	7.5	https://vulners.com/githubexploit/1C08D31D-AA5F-5319-B3F7-D0A3694E91F6	*EXPLOIT*
    	CVE-2020-27216	7.0	https://vulners.com/cve/CVE-2020-27216
    	CVE-2019-10241	6.1	https://vulners.com/cve/CVE-2019-10241
    	SRC-2021-0017	5.3	https://vulners.com/srcincite/SRC-2021-0017	*EXPLOIT*
    	PACKETSTORM:180705	5.3	https://vulners.com/packetstorm/PACKETSTORM:180705	*EXPLOIT*
    	PACKETSTORM:164590	5.3	https://vulners.com/packetstorm/PACKETSTORM:164590	*EXPLOIT*
    	MSF:AUXILIARY-GATHER-JETTY_WEB_INF_DISCLOSURE-	5.3	https://vulners.com/metasploit/MSF:AUXILIARY-GATHER-JETTY_WEB_INF_DISCLOSURE-	*EXPLOIT*
    	KS:SCANNER-HTTP-CVE_2021_28169_DETECT	5.3	https://vulners.com/kittysploit/KS:SCANNER-HTTP-CVE_2021_28169_DETECT	*EXPLOIT*
    	EDB-ID:50478	5.3	https://vulners.com/exploitdb/EDB-ID:50478	*EXPLOIT*
    	EDB-ID:50438	5.3	https://vulners.com/exploitdb/EDB-ID:50438	*EXPLOIT*
    	CVE-2024-6763	5.3	https://vulners.com/cve/CVE-2024-6763
    	CVE-2023-26049	5.3	https://vulners.com/cve/CVE-2023-26049
    	CVE-2023-26048	5.3	https://vulners.com/cve/CVE-2023-26048
    	CVE-2021-34429	5.3	https://vulners.com/cve/CVE-2021-34429
    	CVE-2021-28169	5.3	https://vulners.com/cve/CVE-2021-28169
    	CVE-2021-28164	5.3	https://vulners.com/cve/CVE-2021-28164
    	CVE-2020-27223	5.3	https://vulners.com/cve/CVE-2020-27223
    	CVE-2019-10247	5.3	https://vulners.com/cve/CVE-2019-10247
    	CVE-2018-12536	5.3	https://vulners.com/cve/CVE-2018-12536
    	B51EA9DC-0B0D-5A64-ABEF-380C2B2D9959	5.3	https://vulners.com/githubexploit/B51EA9DC-0B0D-5A64-ABEF-380C2B2D9959	*EXPLOIT*
    	9A68A65E-1A3C-5F85-BC5B-D3B9AF89FD8F	5.3	https://vulners.com/githubexploit/9A68A65E-1A3C-5F85-BC5B-D3B9AF89FD8F	*EXPLOIT*
    	1337DAY-ID-36980	5.3	https://vulners.com/zdt/1337DAY-ID-36980	*EXPLOIT*
    	1337DAY-ID-36930	5.3	https://vulners.com/zdt/1337DAY-ID-36930	*EXPLOIT*
    	E-730	5.0	https://vulners.com/dsquare/E-730	*EXPLOIT*
    	CVE-2022-2047	4.0	https://vulners.com/cve/CVE-2022-2047
    	CVE-2021-28163	4.0	https://vulners.com/cve/CVE-2021-28163
    	CVE-2021-34428	3.6	https://vulners.com/cve/CVE-2021-34428
    	CVE-2023-36479	3.5	https://vulners.com/cve/CVE-2023-36479 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-dombased-xss </td>
<td colspan="6"><pre>Couldn't find any DOM based XSS. </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-csrf </td>
<td colspan="6"><pre>
Spidering limited to: maxdepth=3; maxpagecount=20; withinhost=192.168.56.253
  Found the following possible CSRF vulnerabilities: 
    
    Path: http://192.168.56.253:8080/continuum/security/login.action;jsessionid=22t7qtiow2xu4ubmu4izorad
    Form id: loginform
    Form action: /continuum/security/login_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    
    Path: http://192.168.56.253:8080/continuum/security/login_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    Form id: loginform
    Form action: /continuum/security/login_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    
    Path: http://192.168.56.253:8080/continuum/security/passwordReset.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    Form id: passwordresetform
    Form action: /continuum/security/passwordReset_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    
    Path: http://192.168.56.253:8080/continuum/security/login.action;jsessionid=22t7qtiow2xu4ubmu4izorad
    Form id: loginform
    Form action: /continuum/security/login_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    
    Path: http://192.168.56.253:8080/continuum/security/login.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    Form id: loginform
    Form action: /continuum/security/login_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    
    Path: http://192.168.56.253:8080/continuum/security/register.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    Form id: registerform
    Form action: /continuum/security/register_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    
    Path: http://192.168.56.253:8080/continuum/security/login.action;jsessionid=22t7qtiow2xu4ubmu4izorad
    Form id: loginform
    Form action: /continuum/security/login_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    
    Path: http://192.168.56.253:8080/continuum/security/passwordReset_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    Form id: passwordresetform
    Form action: /continuum/security/passwordReset_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    
    Path: http://192.168.56.253:8080/continuum/security/register_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
    Form id: registerform
    Form action: /continuum/security/register_submit.action;jsessionid=1pmg53m4bmm6d1wub9ihplw0qy
 </pre></td>
</tr>
<tr class="script">
<td></td>
<td>http-slowloris-check </td>
<td colspan="6"><pre>
  VULNERABLE:
  Slowloris DOS attack
    State: LIKELY VULNERABLE
    IDs:  CVE:CVE-2007-6750
      Slowloris tries to keep many connections to the target web server open and hold
      them open as long as possible.  It accomplishes this by opening connections to
      the target web server and sending a partial request. By doing so, it starves
      the http server's resources causing Denial Of Service.
      
    Disclosure date: 2009-09-17
    References:
      https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2007-6750
      http://ha.ckers.org/slowloris/
 </pre></td>
</tr>
</table>
<h3>Remote Operating System Detection</h3>
<ul>
<li>Used port: <b>21/tcp</b> (<b>open</b>)  </li>
<li>OS match: <b>Linux 3.10 - 4.11</b> (<b>97%</b>)</li>
<li>OS match: <b>Linux 3.13 - 4.4</b> (<b>97%</b>)</li>
<li>OS match: <b>Linux 3.16 - 4.6</b> (<b>97%</b>)</li>
<li>OS match: <b>Linux 3.2 - 4.14</b> (<b>97%</b>)</li>
<li>OS match: <b>Linux 3.8 - 3.16</b> (<b>97%</b>)</li>
<li>OS match: <b>Linux 4.4</b> (<b>97%</b>)</li>
<li>OS match: <b>Linux 3.13</b> (<b>94%</b>)</li>
<li>OS match: <b>Linux 4.2</b> (<b>92%</b>)</li>
<li>OS match: <b>Linux 3.13 - 3.16</b> (<b>91%</b>)</li>
<li>OS match: <b>OpenWrt Chaos Calmer 15.05 (Linux 3.18) or Designated Driver (Linux 4.1 or 4.4)</b> (<b>91%</b>)</li>
</ul>





<h3>Host Script Output</h3>
<table>
<tr class="head">
<td>Script Name</td>
<td>Output</td>
</tr>
<tr class="script">
<td>smb-vuln-ms10-054 </td>
<td><pre>false </pre></td>
</tr>
<tr class="script">
<td>smb-vuln-regsvc-dos </td>
<td><pre>
  VULNERABLE:
  Service regsvc in Microsoft Windows systems vulnerable to denial of service
    State: VULNERABLE
      The service regsvc in Microsoft Windows 2000 systems is vulnerable to denial of service caused by a null deference
      pointer. This script will crash the service if it is vulnerable. This vulnerability was discovered by Ron Bowes
      while working on smb-enum-sessions.
          
 </pre></td>
</tr>
<tr class="script">
<td>smb-vuln-ms10-061 </td>
<td><pre>false </pre></td>
</tr>
</table>

<br><a href="javascript:toggle('metrics_192.168.56.253');">
    Misc Metrics <span class="noprint"><small> (click to expand)</small></span></a><div id="metrics_192.168.56.253" class="hidden"><table cellspacing="1">
<tr class="head">
<td>Metric</td>
<td>Value</td>
</tr>
<tr>
<td>Ping Results</td>
<td>arp-response</td>
</tr>
<tr>
<td>System Uptime</td>
<td>691 seconds  (last reboot: Sun Dec 27 19:05:19 2026)
        </td>
</tr>
<tr>
<td>Network Distance</td>
<td>1 hops</td>
</tr>
<tr>
<td>TCP Sequence Prediction</td>
<td>Difficulty=259 (Good luck!)</td>
</tr>
<tr>
<td>IP ID Sequence Generation</td>
<td>All zeros</td>
</tr>
</table></div>
</div>
</div>
<div id="menubox" class="noprint">
<a href="#top"><small>Go to top</small></a><br><a href="javascript:toggleAll('closed');"><small>Toggle Closed Ports</small></a><br><a href="javascript:toggleAll('filtered');"><small>Toggle Filtered Ports</small></a>
</div>
</body>
</html>
