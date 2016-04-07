Assistance
----------

Usage:

  wap [options] -p <project>
  wap [options] file(s) 

Options:

	* -a: detects vulnerabilities, without corrected them

	* -s: shows only global summary

	* -sqli: detects SQLI vulnerabilities. If not used with -a, also automatically corrects them

	* --dbms <dbms>: specifies DBMS used by the application. Available DBMS: MySql, DB2, PostgreSQL. This option is only used with -sqli option and by default 				  MySQL is selected. Options used to DBMS: mysql, db2, pg

	* -ci: detects RFI/LFI/DT/SCD/OS/PHP Injections vulnerabilities. If not used with -a, also automatically corrects them

	* -xss: detects Reflected and Stored XSS vulnerabilities. If not used with -a, also automatically corrects them

	* -all: detects all types of vulnerabilities. The same of "-sqli -ci -xss". If not used with -a, also automatically corrects them

	* -out <arg>: forwards the stdout to a file specified in arg

	* -p <project>: specifies full project location

	* file(s): specifies full path of php file or php files

	* -h, -help: display this information 


If you encounter problems with WAP, help is available! 
