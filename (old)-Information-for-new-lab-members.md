[link text](../resources/test.md)



= Intro =
Welcome to the Kortemme Lab! ''Please add any information you think is useful here''

== Campus Map ==

[http://kortemmelab.ucsf.edu/directions.html Here] is a copy of the campus map.

== Wet / Experimental lab guidelines ==

If you will be working in the wet lab, please read [[Media:Experimental_Kortemme_Lab.pdf|this document]] which explains our guidelines and general information on basic experimental procedures. Please also read the [[Media:safety_training_for_new_members.pdf|safety training for new members]]. This is the list of safety courses that new members need to take BEFORE they start working in the lab. Before doing any safety training, new lab members need to request an RIO account. To do so, follow [[Media:Requesting_RIO_account.pdf|these instructions]].

You should also read about [[Media:plasmid_record_keeping.pdf|how plasmid record keeping works in the lab]] which is particularly important if your plasmid is going to be published.

Follow [[Media:lab_coat_instructions_kortemmelab.pdf|these instructions]] to get a lab coat (and goggles) from UCSF.



==Gel Imager==
We use the imager in the Krogan lab. They use EtBr, so be mindful of possible contamination in the area. 
Ask any of your colleagues for the password to access this machine. Images stored on the network (SAVE DATA HERE -> Kortemme Lab -> ...) can be accessed from your workstation, using the same combination of username and password as to log in on the imager. 
UV-protective face shields are available if you need to cut out bands while exposing - please also be mindful of possible exposure of colleagues nearby. NOTE: The face shields in our area of the lab are for hazard/debris protection, but do not filter UV rays.

= Useful resources =

== This wiki ==

Has a lot of information on lab procedures, protocols, and IT setup.

== Lab knowledgebase ==

This is primarily used to store IT admin information but some of it is more broadly useful e.g. if you need to [https://guybrush.ucsf.edu/trac/knowledgebase/ticket/91 run the DDG benchmark on the cluster]. The information is stored in Trac which can be used to create work 'tickets' for software development - it is a cross between a todo list and a wiki. If you would like a personal Trac set up for your work, just ask one of the IT admins.

We use the knowledgebase (KB) to store solutions to (mainly IT) problems which occur infrequently or for problems which may arise for future lab members e.g. LDAP configuration, file server hardware failures. 

To log into the KB as a read-only user, the username is labuser. Ask one of the IT admins for the password (it is stored in the keypass file in the Trac section). 

The full list of tickets is here:

* https://guybrush.ucsf.edu/trac/knowledgebase/report/6

Information on how to set up new accounts can be found [https://guybrush.ucsf.edu/trac/knowledgebase/ticket/16 here]. Permissions can also be updated using the Admin section of the relevant Trac.

== Local lab website ==

The [https://guybrush.ucsf.edu/local/ local lab website] has some useful tools and links.

= IT setup =


== Security ==

Before using IT resources at UCSF, please review the following information. The consequences for breaches in confidentiality can be severe so it is important that you are aware of the necessary precautions:

* [https://it.ucsf.edu/how_do/encrypt-my-personal-laptopdesktop-installation-guidelines Guidelines for securing laptops/desktops]
* [http://it.ucsf.edu/services/email-mobile-access Guidelines for securing mobile devices]
* [https://it.ucsf.edu/policies/unified-ucsf-enterprise-password-standard-0 UCSF Standard for passwords]
* [http://hipaa.ucsf.edu/Privacy_Handbook.pdf Privacy regulations handbook]
* [http://hipaa.ucsf.edu/education/downloads/HIPAA101Training.pdf Training material] for HIPAA (Health Insurance Portability and Accountability Act, a federal law) privacy and security
* [http://hipaa.ucsf.edu/education/downloads/ProtectPrivacySecurity-PHI-PII.pdf Summary information]
* [http://hipaa.ucsf.edu/documentation/downloads/Final_Omnibus_Rule_Summary.pdf Summary information]

'''Contact information'''

The [http://it.ucsf.edu/security IT Service Desk] can be reached at (415) 514-4100.

To report an actual or suspected privacy breach, contact the [http://hipaa.ucsf.edu UCSF Privacy Office] at (415) 353-2750.

== Preliminaries == 

Here are a few things you may want / will need to get set up for the lab:

* Get a PC assigned to you
* Get a Kortemme Lab network account created
* Get added to the lab's user database and sign up for lab meeting emails (see below)
* Get a UCSF email address [contact Joslyn or Aileen Paterson]
* Get a QB3 account to access the cluster [contact Aileen Paterson]
* Add your laptop to our backup system
* Ask to be added to the Google group (kortemmelab@googlegroups.com)
* Get set up with our internal [[Lab_git_repository|git]] repository
* Ask for the Rosetta wiki username/password

We use single sign-on for many of our IT services. Your network account username and password will also work for the wiki and for many of our internal websites. The git repository is based on ssh keys access like GitHub.

Except where noted, ask Shane to set these up (or Kyle, Ming, or Ryan if Shane is out of the lab).

There is more information about our IT setup, including disk quotas, [[IT Information | here]] as well as our [http://albana.ucsf.edu/backrub/cgi-bin/rosettaweb.py?query=admin stats page] (click on the Admin button).

== Email client setup ==

[http://its.ucsf.edu/main/service_catalog/email/popimap.html This page] lists the POP and IMAP settings for email clients. The authentication method (if your client asks you to specify it) is 'Normal password'.

== Getting started with Rosetta ==

There are instructions on how to get started with Rosetta on the [https://wiki.rosettacommons.org/index.php Rosetta wiki*] and in the [http://www.rosettacommons.org/manuals/archive/rosetta3.3_user_guide/build.html Rosetta manual]. The first steps (taken from the Rosetta wiki) are as follows. Click [https://wiki.rosettacommons.org/index.php/NewNewDevelopersPage here] and complete them.

* Sign the Developer's agreement
* Join the Mailing Lists
* Create a Rosetta wiki account. This will let you edit the Rosetta wiki and set up a user page for you. This is not the same account that you use to logged in to the wiki.
* Setup a GitHub account
* Your first commit with your git account should be to add yourself to the Developers' contact information
* Read the page on community etiquette.

*Ask another lab member for the Rosetta wiki password if you do not know it.

=== Working with PDB files / bioinformatic sources  ===

We work with [http://www.rcsb.org/pdb/home/home.do Protein Data Bank] (PDB) files a lot in our use of Rosetta (mainly those captured using X-ray crystallography rather than NMR). If you are new to using PDB files or have any questions or problems, chances are that one of the lab members may be able to help. Some of the things to be aware of are: insertion codes, alternate conformations, and B-factors. Rosetta can read and write PDB files. However, it is important to realize that when Rosetta creates PDB files, it uses its own residue numbering scheme - the residue IDs are integers, beginning at 1 and with no insertion codes. This does not correspond with the numbering scheme in the PDB files however we have tools available to map between these schemes (see below).

The PDB file format is well-documented by the RCSB [http://www.wwpdb.org/docs.html here]. Besides the PDB format, there is also an XML version (PDBML) and the [http://mmcif.rcsb.org/ mmCIF format]. Note that the newer formats (PDBML, mmCIF) probably contain extra information than the PDB file. For example, PDBML files contain a mapping from the ATOM records to the SEQRES/FASTA sequence.

The [http://www.uniprot.org/ Universal Protein Resource] (UniProt) is a resource which collects and catalogs protein sequences. Most PDB files only contain portions of the full protein sequence that were able to be captured. UniProt contains the full sequences as well as recording which PDB files relate to which parts of the sequences.

The European Bioinformatics Institute (EBI) [http://www.ebi.ac.uk/pdbe/docs/sifts/ SIFTS database] maps between UniProt sequences and PDB files. This mapping is more detailed than that provided by UniProt - UniProt maps ranges of PDB residues to ranges of sequences; SIFTS maps between individual residues. This mapping is provided by XML files e.g. [ftp://ftp.ebi.ac.uk/pub/databases/msd/sifts/xml/1xyz.xml.gz see here].

Other useful resources for the lab include the [http://www.ncbi.nlm.nih.gov/genbank/ GenBank] (NIH genetic sequence database), the [http://pfam.sanger.ac.uk/ PFAM database] of protein families, and the [http://sfld.rbvi.ucsf.edu/django/ Structure Function Linkage Database] (SFLD) which is based [http://babbittlab.ucsf.edu/resources.html upstairs].

'''Our tools repository'''

The RCSB PDB site, the UniProt website, and the EBI all have web interfaces or generic URLs that you can use to interact with the databases or download resources. However, we also have the tools available to easily download these files in our [http://guybrush.ucsf.edu/gitlab/kortemme-lab/tools Python tools repository]. If you need to work with these files through scripts, it could save time seeing if the functionality you need is already provided in the tools repo. Otherwise, feel free to update the scripts or ask the author to add the functionality you need.

The bio package in the repository has a number of modules for interacting with bioinformatic resources. Above, we mentioned that there is a mapping from Rosetta residue IDs to PDB ATOM residue IDs, a mapping from PDB ATOM residue IDs to the SEQRES/FASTA sequence, and mappings from the ATOM IDs and SEQRES/FASTA sequences to the UniParc sequences. The ResidueRelatrix class in the relatrix.py module is designed to parse all of this residue mapping information for you and present it in the form of Python dicts.

The bio package also contains modules to read PDB files and present them as Python objects with elements and functions. Again, if any functionality is lacking, bring it up at a development meeting and we can add it.

The repository is there to avoid duplicated work and also so that you do not have to write XML parsers or worry about mapping between residue ID schemes if you have just joined the lab. It is a collaborative resource so if you write any useful code, please feel free to add it to the repository.

=== Downloading Rosetta and PyRosetta ===

You can download the release versions of Rosetta and PyRosetta through the UW website. First, you will need to apply for an [http://depts.washington.edu/uwc4c/express-licenses/assets/rosetta+pyrosetta/ academic license] for each program if you have not already done so. When you receive the emails with the two licenses:
* download Rosetta from the [http://www.rosettacommons.org/software/ RosettaCommons site].
* download PyRosetta from the [http://www.pyrosetta.org/dow PyRosetta site]. The Scientific Linux build should cover the Linux distributions we use in the lab.

Alternatively, you can check out development versions of both programs from the Rosetta git repository. There are detailed instructions in the [https://wiki.rosettacommons.org/index.php/GithubWorkflow new developers' pages] on the Rosetta wiki. Briefly, the command to download the HEAD revisions is:
 curl -OL https://raw.github.com/RosettaCommons/rosetta_clone_tools/master/get_rosetta.sh && bash get_rosetta.sh

=== Building Rosetta ===

It is useful to install [http://www.rosettacommons.org/manuals/archive/rosetta3.3_user_guide/scons.html SCons] for building Rosetta. It can be much slower than cmake but easier to use in the beginning. These are some example SCons commands all of which should be run in the rosetta_source directory. Bear in mind that building all binaries can take 1-2 hours depending on your hardware:

* To build ALL dynamically-linked debug binaries:
 ./scons.py bin
* To build ALL statically-linked debug binaries:
 ./scons.py bin extras=static
* To build ALL statically-linked release binaries:
 ./scons.py bin mode=release extras=static
* The optional -j flag can be used if you have more than one core to speed up compilation and building. For example, to build dynamic release binaries using up to 8 cores:
 ./scons.py bin mode=release -j8
* To build ONE particular application (a dynamic release build of the KIC protocol in this example):
 ./scons.py mode=release bin/loopmodel.linuxgccrelease
* To build ONE particular application (a static debug build of the sequence_tolerance protocol in this example):
 ./scons.py bin/sequence_tolerance.linuxgccdebug extras=static
* The optional SCons flags --max-drift=1 and --implicit-deps-unchanged can considerably speed up builds. The first flag causes MD5 checksums to be cached and reused in successive SCons calls which avoids the checksum overhead. The second flag should only be used if you have not altered the code such that the implicit dependencies have changed. See [http://www.scons.org/wiki/GoFastButton here] for more details. For example, this command will generally do a fast build using 8 cores:
 ./scons.py --max-drift=1 --implicit-deps-unchanged -j8

* Another useful flag is extras=mysql which enables writing structure information to a database. This is covered in more detail [[FeaturesDatabase|here]].

More examples can be found in the [http://www.rosettacommons.org/manuals/archive/rosetta3.4_user_guide/d8/df1/build.html Rosetta manual].

If you are going to run the binaries on the cluster, it can be useful to build static binaries to be sure that they work. The cluster runs, at the time of writing, CentOS 6.2 on its nodes. However, CentOS typically uses older, proven versions of the C/C++ libraries so if your OS is more up-to-date, dynamically built binaries may fail. The 64-bit nodes also do not support 32-bit dynamically built executables. In these cases, building static binaries is generally necessary. 

That said, dynamic binaries can sometimes run faster than static binaries. One example was the KIC loop modelling protocol (Rosetta binary name: loopmodel). For certain revisions, a static binary of this could be up to 1GB in size whereas the dynamic binary is 15KB. Runs with the static binary in this case take orders of magnitude longer to complete. This binary bloat seems to have been fixed in recent versions of Rosetta but it is something to keep in mind.

To build Rosetta on a Mac, you'll need to install Xcode, which includes the "Developer Tools" (compilers etc.). On older versions of OS X it came on a CD/DVD, for newer versions it is available in the App store for free. Depending on the version you may need to explicitly ask for the "command line tools" to be installed (see Preferences -> Downloads in the Xcode menu).

==== Building Rosetta on the cluster ====

* Read [[https://kortemmelab.ucsf.edu/wiki/index.php/GitHub/GitLab_Access_from_the_Cluster this guide]] on how to setup a Rosetta checkout on the cluster
* Compilation should not be done on chef or sous. One option is to ssh from chef/sous into iqint and then compile from there.
* iqint is used by many people for interactive testing and compilation so we should play nice when compiling. The machine has 16 cores (run 'cat /proc/cpuinfo') so a full release build can be kicked off with:
 ./scons.py bin mode=release -j8
* As a ballpark figure, a full build of trunk from scratch on June 19th 2015 using 8 cores on iqint took 52 minutes.

The command above will build all user pilot apps which is sometimes useful. However, as these apps can be works-in-progress (they are not released to the public) and are not crucial to the build, they sometimes contain bugs which kill compilation. You can ignore certain pilot apps by removing them from the src/pilot_apps.src.settings.all file if this happens.

=== Building PyRosetta ===

If you have trouble building PyRosetta, let Shane know and he can edit the information here.

==== Ubuntu/Mint 64-bit ====

At the time of writing, setting up PyRosetta on Mint 13 (Maya) and presumably Ubuntu 12.04 (Precise Pangolin) was a little involved. I wrote some instructions on how to do so [http://www.rosettacommons.org/content/trouble-building-pyrosetta-linux-mint-13-maya-64-bit-ubuntu-1204-precise-pangolin here].

For slightly older versions of Ubuntu/Mint, the following may work:

 <nowiki>sudo apt-get install build-essential libbz2-dev libncursesw5-dev libreadline-gplv2-dev libssl-dev libgdbm-dev libc6-dev libsqlite3-dev tk-dev mysql-client libmysqlclient-dev libpython2.6</nowiki>
If this command fails, remove the failed package(s) from the apt-get command line and try again. Take note of those that failed though in case they are needed. The Python 2.6 shared libraries are required for running PyRosetta on 64-bit Linux distributions. These are found in the libpython2.6 package for some versions of Ubuntu/Mint. If libpython2.6 is not found then you will need to build Python 2.6 (or ask Shane to).

Hopefully you will now be able to install PyRosetta based on the instructions in the FAQ on the [http://www.pyrosetta.org/ official website].

=== Things you need to know before running Rosetta ===

You should read this part of the Rosetta user guide: [http://www.rosettacommons.org/manuals/archive/rosetta3.3_user_guide/ Things you need to know before running Rosetta].

You can also take a look at our collection of [[Common Rosetta command lines]].

=== Adding third party code/libraries/data to Rosetta or our repository ===

We should be careful when incorporating outside code/libraries/data to either our local repository or to the Rosetta repository. Some of these features can contain [http://en.wikipedia.org/wiki/Viral_license viral licenses] e.g. GPL which compromise the entire codebase from a legal standpoint. If there is any code we plan to keep private, commercialize, or otherwise maintain under our control then we cannot add these types of sources to that repository. This would be a UCSF legal matter so if we have any concerns, we should find out who to contact within UCSF.

Specifically concerning Rosetta, this was taken from an email from Rocco Moretti on the Rosetta mailing list on 2013/05/15:

''Our legal contact did seem to be receptive evaluating individual libraries/licenses on a case-by-case basis. So if you have a particular library which you might wish to include but are uncertain on the legal appropriateness, you can send an email to Scott Smith (ssmith73@uw.edu). Just be prepared to go into detail on which library you want to include, what the license is, how it'll be used in Rosetta, etc.''

== Lab software repositories ==

We have a number of git repositories in the lab. Some of these are for specific projects e.g. we have a repository for each website we run. The Gen9 project has an associated repository as does the DDG database API. Most of these are hosted locally via a GitLab server but the lab tools repository is hosted on GitHub (https://github.com/Kortemme-Lab/klab). Our benchmark captures are also hosted on GitHub.

To avoid code drift, some of these repositories rely on central tools in the klab repository. This repository can be checked out from GitHub directly or installed with PyPi (pip install klab). The best-practice is to check out the repository using one of the commands Kyle describes in the repository README file.

Some projects rely on a number of additional Python packages. To work with these, it is advisable to set up a [http://docs.python-guide.org/en/latest/dev/virtualenvs/ virtual environment]. A virtual environment lets you install as many packages and specific versions of those packages without affecting the system Python installation.

As an example, we will set up a virtual environment to be used for the DDG database API repository (the "ddg" repository on GitLab).

=== Setting up an environment for the DDG database API ===

workon is a Linux tool which allows us to switch between virtual environments easily.
 workon
 echo <nowiki>$</nowiki>WORKON_HOME
 mkvirtualenv ddg
 deactivate

We can now use this virtual environment as follows:
 workon ddg

You should notice the shell prompt change to reflect the current virtual environment. To see a list of available environments, type "workon" with no parameters. To exit the virtual environment, type "deactivate".

The ddg repository relies on a number of dependent packages. We can install these inside the virtual environment:
 pip install python-magic
 pip install matplotlib
 pip install MySQL-python
 pip install numpy
 pip install pandas
 pip install rpy2
 pip install scipy
 pip install SQLAlchemy
 pip install image
 pip install lxml


These will take some time to install so you may want to run them as one command:
 pip install python-magic matplotlib MySQL-python numpy pandas rpy2 scipy SQLAlchemy image lxml

Finally, we install the klab package:
 pip install -e git+ssh://git@github.com/Kortemme-Lab/klab.git#egg=Package

To see a list of installed packages and their versions, run:
 pip freeze

== QB3 Cluster ==

The cluster is managed by the QB3 group and uses Sun SGE. There is a QB3 wiki for the cluster with information [https://salilab.org/qb3cluster/FrontPage here]. Ask someone in the lab for the username and password.

=== Access ===

You will need a Kerberos login and a cluster account to access the cluster. You should ask Scooter Morris (scooter@cgl.ucsf.edu) to request that the Kerberos account be set up. When the Kerberos account is active, email Joshua Baker-LePain to create the account to log in to the cluster submission hosts.

=== Cluster structure ===

The cluster has two job submission hosts, chef@compbio.ucsf.edu and sous@compbio.ucsf.edu. These are the machines to log in to when submitting jobs. There are also three interactive nodes - optint, optint2, and iqint - which you can log in to from chef or sous. These are set up like the nodes used to run jobs. They are used to compile binaries for the cluster and can also be used for *very short* test runs before submitting a large job. Chef has a different architecture and does not allow running anything that involves binaries, so use iqint to make sure that your command lines and parameters work as expected. If you wish to build dynamic binaries, build on these machines to make sure that the linked libraries will be available when the job runs on the cluster.

At the time of writing, optint is fairly old and error-prone so use optint2 or iqint. With 16 cores, building on iqint is quite fast.

=== Submitting jobs === 

The QB3 wiki has instructions on how to create scripts for running on the cluster.

=== Saving your data ===

The cluster policy is that files may be arbitrarily removed, particularly if you are over your disk quota. This rarely happens but best-practice is to copy your files to our file server when your run completes. The fastest method of copying files is by logging into the file server (ganon) directly as copying over NFS (i.e. copying from any workstations/server to /kortemmelab) is about 20x slower. There are two rsync commands given below depending on whether you want to silently transfer files or see a list of files being transferred.

  ssh ganon
  # silently copy without compression
  rsync -au <yourusername>@chef.compbio.ucsf.edu:~/your/directory /kortemmelab/data/<yourusername>/your/directory 
  # or copy without compression, listing transferred files
  rsync -au --human-readable --progress <yourusername>@chef.compbio.ucsf.edu:~/your/directory /kortemmelab/data/<yourusername>/your/directory

Note that compression (-z flag) is not used. This speeds up transfers by 2x. If the file server is not being heavily used, you should get transfer speeds of ~600 MB/minute.

=== Overview ===

There are some things to be aware of when submitting jobs on the cluster:
* It is bad practice to submit thousands of jobs at once as this can overwhelm the queue master. If you need to submit thousands of jobs then read the wiki documentation about array jobs.
* Too short jobs can also overwhelm the scheduler. In particular, the scheduling interval is 1 minute, so jobs running faster than this are likely to cause problems.
* Each processor of a node can run multiple jobs. This becomes important when the cluster is running at capacity (see below).
* Setting the runtime in scripts (e.g. "#$ -l h_rt=24:00:00") is very important as it determines which queues your job can be submitted to.
* Be aware that the runtime you specify is in terms of ''wall time'' i.e. real-world time, and not CPU time. If the processor your job is running on is also running other jobs then your job may take longer than you expected to run. For this reason, overestimate the runtime in the script to some degree.
* You also need to specify how much memory you job will need at most (e.g. "#$ -l mem_free=2G") -- if it uses more, it may crash the node, and kill other jobs running on that same node along the way.
* You should have 200G of storage on /netapp, the high-performance cluster file system. Use "quota -s" to find out how much you're currently using. Also note that /netapp is not backed up, so you need to save your results back to our own filesystem.

It also helps to understand how the queue system works. There are three main queues.
* For small jobs that will complete in less then 30 minutes, submit to the short queue. Do not forget to specify the time in the cluster script - jobs which are specified as taking longer than 30 minutes but submitted to the short queue will be queued indefinitely and never run.
* For all other jobs, it is usually best to submit without specifying a queue. The job will usually end up in either the lab or the long queue. Jobs in the lab queue are given priority based on entry time and the contribution of the lab (e.g. Kortemme lab currently 9.4%, see the [https://salilab.org/qb3cluster/Statistics_and_Grid_Usage table on the cluster usage page]) to the cluster. Jobs in the long queue run "fully niced", i.e., when there are more jobs on a node than cores available, each job from the long will only run for a fraction of the time, while jobs from the lab queue on the same node have "first priority".  When the cluster is not running at capacity, you do not need to worry about which queue you are in. However, during peak times and if your job is urgent, waiting times on the long queue may be excessive. In this case, specify the lab queue. You can use "qstat -j <JOB_ID>" to check the actual CPU time your job has been using so far.

If you have any questions on how to use the cluster, feel free to ask. There are a number of scripts floating around the lab for making job submission easier and the webserver uses a Python scheduler which may be worth a look.

== Lab meeting notifications ==

The [[Lab Meetings]] are posted on this wiki. You can also sign up to them by email. There are three mailing lists - daily (email sent on the day of a meeting), weekly (an email of the meetings for the week sent on Monday), and update (emails sent when the list of meetings changes). Ask the administrator to add you onto any lists you wish to join.

We also have a Google Calendar with the lab meetings. Again, ask the admin for an invitation. iCal can also be set up similarly.

In addition to the regular lab meetings and [[Journal Club meetings]], we have [[DeGrado lab joint meetings|joint meetings with the DeGrado group]] as well as [[Rosetta development meetings]]. To get updates about the Rosetta meetings, add your name and email address to the corresponding wiki page.

== UCSF Cloud storage ==

UCSF has an online storage solution similar to Dropbox called [http://it.ucsf.edu/services/ucsf-box UCSF Box]. Users have 60 GB of storage and can upload files up to 5 GB in size. You can access this service using your MyAccess account.

Note that this storage should not be used for ePHI, FERPA or sensitive data for security reasons.

== Websites and databases ==

We have a MySQL server running on our computational server (Guybrush). If you would like to create a database for your work, please feel free to ask Shane or Kyle. We can also set up your database to be backed up nightly.

Many of our lab websites are now using the [http://turbogears.org/ TurboGears] framework. This is a Python-driven webserver framework with HTML templates using the model-view-controller model. In short, the framework allows you to get a website up and running quickly with some knowledge of Python and HTML. Because many of our websites and the [http://rosie.graylab.jhu.edu/ ROSIE] online Rosetta server use this framework, code sharing between projects becomes much easier. In TurboGears, the database layer can be abstracted out with SQLAlchemy which makes it easier to follow/write some database code. TurboGears is set up to use the Twitter [http://getbootstrap.com/ Bootstrap] user interface framework which is highly customizable. It also uses [http://jquery.com/ jQuery] which is a powerful Javascript library.

We have a TurboGears development environment set up on Guybrush which makes it incredibly easy to set up a default site. We also have an authentication module written for the lab which makes it quite easy to add user authentication via GitHub or our lab's single sign-on server. Using this framework, it is possible to get a database-backed website with user accounts up and running within a couple of hours and the framework is designed such that you spend most of your time on development rather than boilerplate code. [https://guybrush.ucsf.edu/trac/knowledgebase/ticket/42 This] ticket in our knowledge-base describes how to get a site up and running.

If you just need to quickly set up a small number of pages, it may be easier to add a section to the [https://guybrush.ucsf.edu/local internal lab website]. This website is already set up with the boilerplate details so you just need to write the individual pages you want to add.

Some examples of our TurboGears websites:
* [https://guybrush.ucsf.edu/revviewer/ Rosetta code reviewer]
* [https://guybrush.ucsf.edu/designs Rosetta designs database]
* [https://guybrush.ucsf.edu/local Internal lab website (alpha version at present)]

=== Database backups ===

Databases are backed up on an opt-in basis so if your database contains important data which should be backed up regularly, please ask Shane or Kyle to add it to the backup script (mysqlbackup.py).

=== Database schemas ===

Database schemas can be viewed on our [https://guybrush.ucsf.edu/local/labadmin/schemas internal website].

== Working with large numbers of similar PDB files ==

It is common in the lab to work with a lot of PDB files which are non-binary and take up a lot of space on disk. tar.gz is typically used to compress the files but in many cases, a better option is 7z/LZMA2 which uses a dictionary to identify similar blocks within files, a common case with PDB files in prediction runs. 

A sample command line which uses LZMA2 compression is:

  7z a -t7z -m0=lzma2 -mx=9 -mfb=64 -md=64m -ms=on <archive name>.7z <directory to archive>

and the command to extract the archive is:

  7z x <archive name>.7z

= Publications =

The lab standard for working on publications is to use Word 2010 on PCs and Word 2011 & Endnote X7 on Macs. If you need a copy of Office and/or a license key for Endnote, let Shane or Ryan know.

Be aware that if you do use other software or versions of Office to work on publications, you may hit annoying issues later on with the bibliography during the final conversion to Word/Endnote.

= Getting around =

== UCSF Shuttles ==

UCSF runs a shuttle bus service which is a good way of getting around parts of the city. You can find the timetables [http://campuslifeservices.ucsf.edu/transportation/shuttles/timetables/default.php here].

If you want to pick up some groceries (e.g. Safeway (B) or Whole Foods (D)) or go to a pharmacy (e.g. Walgreens (B)), you can get the Green shuttle to China Basin (A). The shuttle leaves just in front of the entrance to our building to the right, on the east side of the street. The shops and shuttle stop are marked in [http://maps.google.com/maps?saddr=Berry+St&daddr=4th+St+to:4th+St+to:399+4th+St,+San+Francisco,+CA+94107&hl=en&ll=37.778271,-122.395967&spn=0.006962,0.009645&sll=37.77848,-122.39676&sspn=0.013924,0.01929&geocode=FZBtQAId-3G0-A%3BFXpsQAId22m0-A%3BFRhvQAIdMGa0-A%3BFUh9QAIdilS0-CnpAEJIfoCFgDHdfs8KYXxR-g&gl=us&mra=ltm&dirflg=w&vpsrc=6&z=17 this map].

== Public transport ==

The [http://www.sfmta.com/cms/home/sfmta.php San Francisco Muni] website can be used to easily plan trips within the city and some surrounding areas. There is a [[Media:Ucsf-mission-bay-8-16.pdf|Muni Light Rail Station]] just past Gene Friend Way for the K/T downtown metro line.

If you prefer to bike around but want to stick to bike lanes, the [http://www.sfbike.org/download/map.pdf San Francisco Bike Map] is very useful. If you want to avoid the many hills of the city, try using the [http://amarpai.com/bikemap/ SF Bicycle Route Planner] to plan your route.

= Local facilities =

== Food and drink == 

The domestic water at the kitchen sinks is good SF drinking water from Hetch Hetchy.

There are a few options on-campus for lunch which are listed [http://campuslifeservices.ucsf.edu/vendors/dining/ here].

Cafe 24 has "Adrenalin Hour" from 3pm-4pm where all coffee drinks, pre-packaged foods and desserts are 1 dollar off. (Shane: I think on Friday evening they sell the leftover cookies etc. off cheap as well?).

The Pub has a loyalty club that you can sign up to and receive daily emails with their daily specials as well as special offers (e.g. a free small coffee on the last day of every month).

Most vendors are part of the [http://campuslifeservices.ucsf.edu/retail/21.454 Bring Your Own Cup] program where you can bring your own cup up to 16 oz. and only pay for a small tea/coffee.

In addition, there are also vending machines located throughout the building. There are two on the 3rd floor - one in Byers Hall in the lobby between our lab and the atrium, and another in Genentech Hall on the right in the corridor past the atrium.

== First aid kit ==

There are band-aids and other supplies in the wet lab in a drawer near the entrance from the kitchen.

== Flashlight ==

There is a flashlight in the drawer with the first aid kit.

== Lab phone ==

There is a mobile phone for the lab located in the wet lab which can be used for local UCSF phone calls or for business calls. The number of this phone is 415-514-4307. To reach an outside line, dial '9' first, and use the full number including 1 (country code), e.g. 9-1-123-456-7890.

== Office supplies ==

Are located in a drawer between the first two rows as you enter the wet lab from the kitchen.

== Photocopier / Printer / Scanner ==

The photocopier and printer are located in the kitchen area near the entrances to the labs. The printer is multi-functional and also acts as a feed scanner.

'''This section needs to be updated w.r.t. the new printer - the instructions below are for the old HP Color LasetJet 4700'''

''Adding the printer in Ubuntu (KDE):''
* &rarr; KDE start button &rarr; Favorites &rarr; System Settings &rarr; Printer Configuration
* Click on New Printer &rarr; New Network Printer
* Select HP Color LasetJet 4700 with the URI dnssd://HP%20Color%20LaserJet%204700%20%5B077D05%5D._ipp._tcp.local/ and click Forward.
* Choose 'Select printer from database' &rarr; HP and click Forward.
* Choose the Color LaserJet 4700 model, the HP Color LaserJet 4700 Postscript driver, and click Forward.
* Fill in any identifiers that you want.
* Print a test page.

''Adding the printer in CentOS:''
* Go to http://localhost:631 in a browser to load the CUPS site.
* Click on Administration -> Find New Printers
* Select the HP Color LasetJet 4700 with the IP address 169.230.84.42.
* When selecting the drivers to use, select the recommended one (usually PostScript) which may not be the default.
* Print a test page.

''Adding the portable scanner to Mac OS X / Windows:''

A portable scanner is kept in a drawer in the wet lab. If you wish to connect it to your PC, you will need to first install the driver and then the scanning software. These can be found at: /kortemmelab/shared/installers/hardware/canonscan-lide100. There are drivers for Mac OS X 10.3 through 10.7 and for Windows XP, 2000, Vista, and 7. The driver is the smaller of the two files. If you are using a different operating system then visit the [http://usa.canon.com/cusa/consumer/products/scanners/photo_scanners/canoscan_lide100#DriversAndSoftware Canon site]
to see if there is a driver available. To date, there are no official Linux drivers listed.

''Using the portable scanner under Linux:''

The group's LiDE scanner is supported by the SANE project in relatively recent versions of Linux.  (It is definitely supported in Fedora 17, and is probably supported in other distributions and a few earlier versions of Fedora as well.)  This means that the scanner can be controlled via a few obscure but generic commands:

 $ scanimage --resolution=300 > output.pnm
 $ convert *.pnm uncompressed.pdf
 $ gs -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/screen -sOutputFile=compressed.pdf uncompressed.pdf

The first command interfaces with the scanner and generates a single *.pnm image file.  I found a resolution of 300 ppi to be the lowest resolution which was still readable.  The second command concatenates any number of *.pnm files into a single *.pdf file.  The third command compresses the resulting *.pdf file by about a factor of ten.

== Recycling ==

Many types of waste can be recycled on-campus. The [http://sustainability.ucsf.edu/stay_informed/recycling_resources recycling resources] page lists locations for recycling batteries, furniture, small electronics, ''etc''. Some materials can be left in the vending machine room on the 3rd floor of Genentech Hall. The room is located in the corridor past the atrium (if coming from Byers Hall) on the north side of the hall.

'''Office paper''':
* There is a slot in the wall to the left of the printer in the kitchen where non-confidential office paper may be left for recycling.

'''Cardboard''':
* Heavy cardboard used for shipping (e.g. equipment, electronics, books) should be flattened and left against the wall just inside the entrance to the wet lab from the kitchen.

'''Plastics''':
* High-density polyethylene plastic (resin identification code 2) can be recycled. Contact recycling@ucsf.edu and they will pick it up.
* Packing peanuts can also be recycled. Contact recycling@ucsf.edu and they will pick them up and send them to a shipper for reuse.
* Polystyrene (resin identification code 6) cannot be recycled at the time of writing (June 2012) however a scheme is in place to start recycling this material. For now, it can be broken down and left in the kitchen trash.

'''Batteries and lightbulbs''':
* Can be recycled in the vending machine room on the 3rd floor of Genentech Hall.

== ATMs ==

Check the [[Media:Ucsf-mission-bay-8-16.pdf|map]] for locations.

Genentech Hall Lobby (inside the west main entrance to Genentech Hall, opposite the seminar room):
* Golden 1

William J. Rutter Center (between the gym and the west entrance to the building):
* Chase
* First Republic

550 F Gene Friend Way (between Cafe Terzetto and the Muni Light Rail Station):
* Bank of America
* Golden 1
* Wells Fargo
