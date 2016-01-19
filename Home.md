Use PyCAM to generate toolpaths suitable for 3-Axis CNC machining 
------------------------------------------------------------------

You can use **svg and dxf files for 2.5D milling** and **stl files for
full 3-axis 3D milling!**

Take a look at some
[*screenshots*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=Screenshots)
for a quick overview of the features. The [*list of
features*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=Features)
gives you more details.

See the [*big picture of
processing*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=BigPictureOfProcessing)
for the CNC workflow from design to the machine.

Read the
[*Installation*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=Installation)
instructions.

Read the [*User
Manual*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=User_Manual)
for usage instructions.

Watch some [*Videos
Tutorials*](https://web.archive.org/web/20140404180353/http://vimeo.com/channels/pycam)
in multiple languages. You are welcome to
[*translate*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=VideoTranslations)
the subtitles to your native language!

Join the [*mailing
lists*](https://web.archive.org/web/20140404180353/http://sourceforge.net/mail/?group_id=237831)
if you want to follow recent developments.

Read our [*development
blog*](https://web.archive.org/web/20140404180353/http://fab.senselab.org/pycam)
about interesting new features and plans.

Check the
[*FAQ*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=FAQ)
section if are looking for answers.

Look for [*alternative
programs*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=OtherPrograms)
generating G-Code for CNC machining, if PyCAM should not fulfill your
needs. In this case: please [*let us know, what's
missing*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=WantedFeatures)!

Add the features that you want to see in PyCAM to the
[*wishlist*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=WantedFeatures)
....

Common workflow 
----------------

A common workflow could look like this:

1.  open an STL model file

2.  configure cutter settings (e.g. drill shape and size)

3.  configure processing settings (e.g. the toolpath strategy, remaining
    > material, ...)

4.  start the toolpath generation

5.  repeat steps 2..4 if you want to add more toolpaths

6.  export the generated toolpaths to a file (in GCode format)

The output (GCode) can be used for
[*EMC²*](https://web.archive.org/web/20140404180353/http://linuxcnc.org/)
and other machine controller software.

Graphical User Interface 
-------------------------

The graphical user interface of PyCAM is based on GTK. All available
features are configurable in different tabs. The complete setup can be
stored in task settings file for later re-use. Read the [*User
Manual*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=User_Manual)
for usage detais.

The [*3D
View*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=3D_View)
is based on OpenGL. It is not strictly required for the operation. But
it is very helpful for making sure that the result meets your
expectations.

Alternatively you can also use most features of PyCAM via its
[*commandline*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=CommandlineExamples)
interface (e.g. for batch processing).

Commandline Interface 
----------------------

PyCAM supports non-interactive toolpath generation. This is useful for
batch processing.

See some
[*examples*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=CommandlineExamples)
for the commandline usage.

Requirements 
-------------

See the requirement list for the different platforms:
[*Requirements*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=Requirements).

Open issues / Plans 
--------------------

Take a look at our
[*TODO*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=TODO)
list.

Development 
------------

Take a look at [*Developer's
Guide*](https://web.archive.org/web/20140404180353/http://sourceforge.net/apps/mediawiki/pycam/index.php?title=Developer's_Guide)
if you want to improve PyCAM.

How to use this wiki 
---------------------

Consult the [*User's
Guide*](https://web.archive.org/web/20140404180353/http://meta.wikimedia.org/wiki/Help:Contents)
for information on using the wiki software.
