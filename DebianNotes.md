These are notes about the integration of this plugin in the Linux [Debian](https://www.debian.org/) distribution and more specifically the [debian-med](https://www.debian.org/devel/debian-med/) blend.

Related examples: [orthanc-webviewer](http://anonscm.debian.org/viewvc/debian-med/trunk/packages/orthanc-webviewer/trunk/debian/), [orthanc-postgresql](http://anonscm.debian.org/viewvc/debian-med/trunk/packages/orthanc-postgresql/trunk/debian/).

The code is there: [dwv-orthanc-plugin.git](http://anonscm.debian.org/cgit/debian-med/dwv-orthanc-plugin.git).

Update process:

    uscan --verbose
    git import-orig --pristine-tar ../dwv-orthanc-plugin_0.3.1.orig.tar.gz
    git push --all
    git push --tags

Install `pbuilder`: follow [PbuilderHowto#The_First_Steps](https://wiki.ubuntu.com/PbuilderHowto#The_First_Steps)

Command options can be stored in a [.pbuilderrc](http://manpages.ubuntu.com/manpages/hardy/man5/pbuilderrc.5.html)

    MIRRORSITE="http://ftp.jp.debian.org/debian/"
    DISTRIBUTION="sid"
    COMPONENTS="main"
    DEBOOTSTRAPOPTS=("--keyring=/usr/share/keyrings/debian-archive-keyring.gpg")
    PBUILDERSATISFYDEPENDSCMD=/usr/lib/pbuilder/pbuilder-satisfydepends-experimental


Links:
* [Maintainer Guide](https://www.debian.org/doc/manuals/maint-guide/)
* [Med Group Policy](http://debian-med.alioth.debian.org/docs/policy.html)