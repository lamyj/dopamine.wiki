# Installing Dopamine from the source code

Dopamine requires the following tools and libraries to build and test correctly,
along with their minimum versions. When possible, you should use the packages
provided by your distribution, but, since this is not always possible, we
provide the backporting instruction for some distributions.

* Build dependencies
  * gcc (>= 4.7.2)
  * cmake (>= 2.8.9)
  * Boost (filesystem, regex, random, threads) (>= 1.49)
  * DCMTK (might need to add -lwrap, -lpthread) (>= 3.6.0-12)
  * ICU (>= 4.8.1.1)
  * Log4cpp (>= 1.0-4)
  * mimetic (>= 0.9.7-3)
  * MongoDB (>= 2.4.8)
  * openssl (>= 1.0.1e)
  * zlib (>= 1.2.7)
  * cgicc (>= 3.2.9)
  * openldap (>= 2.4.23)
* Test dependencies
  * Python (>= 2.7.3)
  * Nose (>= 1.1.2)
  * Qt 4 (>= 4.8.2 Debian 7)

## Preparing the system

### Debian 8 and Ubuntu 14.04

All required packages are in the official repositories of the distribution and
can be installed using `apt-get`:

```
apt-get install \
  build-essential cmake libdcmtk2-dev dcmtk libmimetic-dev \
  libmongo-client-dev libcgicc5-dev python-nose libqt4-dev \
  liblog4cpp5-dev libldap2-dev libssl-dev libwrap0-dev \
  mongodb libboost-filesystem-dev libboost-system-dev \
  libboost-regex-dev libboost-random-dev libboost-thread-dev \
  libboost-test-dev mongodb-dev gettext python-nose
```

### Debian 7

MongoDB must be pulled from the [`backports`](http://backports.debian.org/)
repository, otherwise the same instructions as for Debian 8 apply:

```
apt-get install \
  build-essential cmake libdcmtk2-dev dcmtk libmimetic-dev \
  libmongo-client-dev libcgicc5-dev python-nose libqt4-dev \
  liblog4cpp5-dev libldap2-dev libssl-dev libwrap0-dev \
  mongodb libboost-filesystem-dev libboost-system-dev \
  libboost-regex-dev libboost-random-dev libboost-thread-dev \
  libboost-test-dev mongodb-dev/wheezy-backports gettext python-nose
```

### CentOS 6

Many required packages are missing from the official and semi-official
repositories, and must thus be backported. We provide
[a script](https://gist.github.com/lamyj/ae0b2e417d12b948e563) to perform this
backport task.

The following scripts should prepare your system for the compilation of
Dopamine:

```
yum -y groupinstall Base "Development Tools"
yum -y install log4cpp-devel openldap-devel qt-devel python-nose

wget http://people.centos.org/tru/devtools-2/devtools-2.repo -O /etc/yum.repos.d/devtools-2.repo
yum -y install devtoolset-2-gcc-c++

wget https://gist.githubusercontent.com/lamyj/ae0b2e417d12b948e563/raw/f8c078db1cdd180abd22b8a8ce6c6ca1837a08b5/backport_centos6.py
python backport_centos6.py
```

## Getting the source

The latest [stable release](https://github.com/lamyj/dopamine/releases) should
be used. You are however free to test any tag or branch from the repository:
after checking it out (`git clone https://github.com/lamyj/dopamine.git`), you
can either fetch the revision corresponding to a specific tag (e.g.
`git checkout v0.3`) or switch to a specific branch
(`git checkout release/v0.3.1`). Note that the `checkout` commands should be
performed from the directory containing the cloned repository.

## Compiling Dopamine

For some distributions, the default compiler has been replaced by a newer
version, which must be enabled before starting the compilation process. Run the
following commands according to your distribution:

* CentOS 6: `. /opt/rh/devtoolset-2/enable`

Dopamine is built using CMake in a dedicated sub-directory. Should anything go
wrong, the compiled files are separated from the source file and can be easily
removed. The `cmake` command might vary according to your distribution, since
DCMTK might declare linkage to only a subset of its full dependencies. Add the
following options to `cmake` (before the final `../`):

* CentOS 6: `-D CMAKE_SHARED_LINKER_FLAGS:STRING="-lpng -lxml2 -ltiff -lCharLS" -D CMAKE_EXE_LINKER_FLAGS:STRING="-lpng -lxml2 -ltiff -lCharLS -lpthread"`

```
mkdir build
cd build
cmake -D CMAKE_CXX_FLAGS:STRING="-std=c++0x" ../
make
```

You should then run the tests, which will start a MongoDB instance if none is
currently running. If a MongoDB instance is already running, the client access
control should be disabled.

The database and ports used by the test have default values of respectively
`dopamine_test`, `11112` (for the listening port) and `11113` (for the
destination C-MOVE port). These default values can be changed using the
following environment variables `DOPAMINE_TEST_DATABASE`,
`DOPAMINE_TEST_LISTENINGPORT` and `DOPAMINE_TEST_WRITINGPORT`. If you have a
running LDAP setup that you want to test, you should define and export the
following environment variables: `TEST_LDAP_SERVER`, `TEST_LDAP_BASE`,
`TEST_LDAP_BIND`, `TEST_LDAP_USER`, `TEST_LDAP_PASSWORD`.

From the build directory, run the tests as such:

```
../tests/run_tests.sh
```

The tests are considered successful if both conditions are met:

* You have a working LDAP setup *and* a line stating `100% tests passed` appears
  or without a working setup, the only two failed tests are
  `AuthenticatorLDAP_AuthorizationTrue` and
  `AuthenticatorLDAP_AuthorizationFalse`
* The last line states `OK`
