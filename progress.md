26-7-2022
--
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Sarat/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Sarat/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{white-space:normal;}
.xl66
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#B4C6E7;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{color:black;
	font-size:6.0pt;
	text-align:right;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl68
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl69
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#C6E0B4;
	mso-pattern:black none;
	white-space:normal;}
.xl70
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#FFE699;
	mso-pattern:black none;
	white-space:normal;}
.xl71
	{color:windowtext;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl72
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#F4B084;
	mso-pattern:black none;
	white-space:normal;}
.xl73
	{font-size:6.0pt;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</head>

<body link="#0563C1" vlink="#954F72">



No | Item | Description/Comments | Status | Misc Info
-- | -- | -- | -- | --
1 | Get   ORB SLAM 3 to work | Get   ORB SLAM 3 source. Compile and install. Run few examples. | Done | Have   done this on a laptop and also a VM. Made a reference doc with installation   steps for future references.
2 | Baseline   Step1: ORB SLAM3 with Laptop webcam | ORB   SLAM 3 must run with the Webcam in the laptop | In   Progress | -tried to run on Ubuntu 22. Had   compatibility issues with python versions. Impact on ORB SLAM3 dependencies   due to multiple co-existing python versions     -Tried running on a VM(Ubuntu 20). Basic run successful. But crahes and   tracking freezes inconsistently.     -tried to run on Ubuntu 20. Having issues with ROS node compilation.      -Melodic not supported on 20. Neotic is supported. But ORB SLAM3 depends on   pythininterp 2.7 but neotic needs > 3     Next step is to downgrade to Ubuntu 18
3 | ORB   SLAM 3 implementation overall underatanding | Understand   the code, modules, etc. | In   Progress | -No documentation explaining internals     -tried to reverse engineer the executable, proved too   difficult.dropped     -tried to generate doxygen control flow graphs, but insufficient     -must try updating comments and then generating graphs
4 | AKAZE   vs ORB | Make   a strong case for motivation as to why AKAZE was chosen | Pending |  



</body>

</html>



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Sarat/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Sarat/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{white-space:normal;}
.xl66
	{font-size:6.0pt;
	font-weight:700;
	text-align:center;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:none;
	background:#D0CECE;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#B4C6E7;
	mso-pattern:black none;
	white-space:normal;}
.xl68
	{color:black;
	font-size:6.0pt;
	text-align:right;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl69
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl70
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#C6E0B4;
	mso-pattern:black none;
	white-space:normal;}
.xl71
	{color:black;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#FFE699;
	mso-pattern:black none;
	white-space:normal;}
.xl72
	{color:windowtext;
	font-size:6.0pt;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



2-8-2022
--
No | Item | Description/Comments | Status | Misc   Info
1 | AKAZE   vs ORB | Make   a strong case for motivation as to why AKAZE was chosen | Done |  
2 | ORB   SLAM 3 implementation overall underatanding | Understand   the code, modules, etc. | In   Progress |  



</body>

</html>
