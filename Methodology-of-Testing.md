> 1. Look at the front page of every site. 
> 2. Look at the source of every page for nuances.
> 3. Start burp suite and start searching for hidden get / post requests.
> 1> . -- test for IDORS
> 1. -- Test for SQL queries in fields where information passes like email submissions
> 1. 4) If there is a field that we need to hack like "reset password question", a) pick the easiest question, b) then go find a list on github, c) utilize burp suite intruder, d) paste that list into intruder, e) add a possible error into grep, get the simple syntax from page source, f) and then click option to follow redirects
> 1. 4.1) Console Attack through web url) One method of attack is to use a "console" with Python. To run a "ls -l" command on a service on a web site with console active is to utilize "import os; print(os.popen("ls -l").read())"
> 1. 1. 4.2) To read a file with Python, use [file=open("<filename>","r"); print("read function: "); print(file.read()); print()"]
2. Look for exploits or vulnerabilities w/ [https://www.exploit-db.com/](https://www.exploit-db.com/)
