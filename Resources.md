# Links

## Cookbook

* 

## Website Links

*     Main site: http://snapdrgn.net/
*     Data site: http://data.snapdrgn.net/person/<id>
*     Ontology: [NB. ticket in JIRA, SNAPDRGN-62, to redirect to http://onto.snapdrgn.net/]
**         Owl file: http://snap.dighum.kcl.ac.uk/owl/snap.owl
**         Human Readible Specs: http://snap.dighum.kcl.ac.uk/ontology/ 

## Triplestore Links

*     SPARQL Query Test page: https://snap.dighum.kcl.ac.uk/query/
*     SPARQL Public Endpoint: https://snap.dighum.kcl.ac.uk/sparql/
*     Triplestore Status Page: https://snap.dighum.kcl.ac.uk/status/

## HowTos

### The Long Version
#### The Basic VM

1. Download and install VirtualBox
2. Download (latest) Ubuntu iso and put it somewhere sensible
3. In VirtualBox
    a. Create new virtual machine (select Linux, Ubuntu64 options - then go with all the defaults)
    b. Run the new VM - you should be prompted to select a drive option. Select the iso (wherever you put it)
    c. Select the language of your choice and press return
    d. Select 'Install Ubuntu Server'
    e. Select language and keyboard as applicable
    f. Set up account as prompted
        Username: minion
        Password: Pwede na?
    g. Partition type: full disk
    h. No proxy
    i. Install OpenSSH and LAMP when given the option
    j. set MySQL root password (part of LAMP setup)
        Password: Pwede na?
    k. complete installation
    l. Select VM and open settings. In Network tab, change 'Attached to' option to "Bridged Adaptor"

##### Helpful Links

* http://www.virtualbox.org/
* http://www.tuaw.com/2009/09/07/how-to-set-up-ubuntu-linux-on-a-mac-its-easy-and-free/
* http://www.wikihow.com/Install-Ubuntu-on-VirtualBox
* http://navet.ics.hawaii.edu/~casanova/VirtualBoxUbuntuHowTo.html
* http://askubuntu.com/questions/271141/is-django-installed-by-default

#### SNAP on Your VM

4. In VM
    a. log In
    b. > sudo apt-get install python-django
    c. > sudo apt-get install libapache2-mod-wsgi
    d. > sudo apt-get instal git
    e. > cd
    f. > git clone https://github.com/SNAPminions/snapcode.git
    g. > sudo nano /etc/apache2/sites-enabled/000-default.conf
        i. In 000-default.conf add
        
        At the top of the file:
        
        WSGIScriptAlias / /home/minion/snapcode/django/root/apache/wsgi.py
        WSGIPythonPath /home/minion/snapcode/django/root
        
        At bottom of virtualHost definition:
        
        <Directory /home/minion/snapcode/django/root/apache>
        <Files wsgi.py>
        Order allow,deny
        Require all granted
        </Files>
        </Directory>
    h. > sudo service apache2 restart
    i. > ifcongig
        Get inet address of eth0 - this is the url for the site. Going to this page in your browser should result in a web page
    j. > sudo apt-get install 4store
    k. > mkdir -m 0777 /var/lib/4store 
        (This is a bit insecure but this is only running in the VM so not a major issue)
    l. > 4s-backend-setup snap
    m. > mkdir /home/minion/snapdata
    n. > sudo apt-get install subversion
    o. > cd /home/minion/snapdata
    p. > svn checkout https://scm.cch.kcl.ac.uk/svn/snapdrgn/data/RDF
        (you need a ldap account with the necessary permissions to do this)
    q. > 4s-backend snap
    r.  > 4s-import snap -v -M http://pir RDF/pir/PIR*
        > 4s-import snap -v -M http://tm RDF/tm/TM*
        > 4s-import snap -v -M http://lgpn RDF/lgpn/lgpn*
        > 4s-import snap -v -M http://bm RDF/bm/bm*
        > 4s-import snap -v -M http://viaf RDF/viaf/viaf*
    s. > 4s-httpd -p 9000 snap
    t. > sudo nano /etc/default/4store
        set default port to 9000
        set default knowledge base to "snap"

#### Helpful Links
* https://docs.djangoproject.com/en/1.7/intro/tutorial01/ (follow the instructions for creating a new project). 

