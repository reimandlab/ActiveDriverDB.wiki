### Updating gene lists

0. Use data exported [as described in here](https://github.com/reimandlab/ActiveDriverDB/wiki/Exporting-and-publishing-data#export-data) to run ActiveDriver and save `results$fdr` data frame as a tab-separated file.

1. Replace the relevant file referred in `active_driver_gene_lists()` in `imports/protein_data.py` or change the paths to point to the updated one.

2. Remove old gene lists:
```bash
./manage.py remove protein_related -m GeneListEntry GeneList
```
3. Load the new lists:
```bash
./manage.py load protein_related -i active_driver_gene_lists
```
4. Commit the changes.

### Quickly re-import mutations

If a database schema migration is needed:

```
./manage.py migrate
```

Then reimport mutations from updated source (e.g. clinvar):

```
./manage.py remove mutations -s clinvar && ./manage.py load mutations -s clinvar
```

### Migration to a new Python3 version

Upgrading Python to a new point release will be required periodically. As the major part of the ADDB are built with Python, this is an important step.

#### 1. Python installation

If the newer Python3 version is not present in your distribution repositories, the best way is to install it manually with:

```bash
# install sqlite3 dependencies
sudo apt-get install sqlite3 libsqlite3-dev

# download
wget https://www.python.org/ftp/python/3.6.3/Python-3.6.3.tgz
tar -xvf Python-3.6.3.tgz
cd Python-3.6.3

# optionally (recommended): --enable-optimizations
# note: it will take much more time to build with optimizations enabled)
./configure --enable-shared

LDFLAGS="-R/usr/local/lib"
make 
make altinstall
export LD_LIBRARY_PATH=/usr/local/lib
```

#### Configure virtual environments and serving

Replace python3 with python3.6 in optimization enabling file:

```bash
vim python3_oo_mode.sh
```

Create a new virtual environment

```bash
python3.6 -m venv virtual_environment_3.6
cp virtual_environment/bin/activate_this.py virtual_environment_3.6/bin/activate_this.py
```

Install all requirements:

```bash
source virtual_environment_3.6/bin/activate
cd ActiveDriverDB/website/
export YES_I_HAVE_THE_RIGHT_TO_USE_THIS_BERKELEY_DB_VERSION=1
pip install -r requirements.txt
pip install -r tests/requirements.txt
```

Run tests:
```bash
./run_tests.sh
```

#### Configure serving with Apache2/WSGI

Replace path to the environment (virtual_environment -> virtual_environment_3.6) in WSGI script:
```bash
vim app.wsgi
```

If your installation was relying on repository provided apache2-wsgi mod integration, uninstall it
```bash
sudo apt-get remove libapache2-mod-wsgi-py3
```

And install (and enable it) from within the environment:
```bash
pip install mod_wsgi
sudo a2enmod wsgi
```

Replace content `/etc/apache2/mods-enabled/wsgi.load` with output of:
```bash
mod_wsgi-express module-config
# e.g.:
# LoadModule wsgi_module "/path-to-your-environment/lib/python3.6/site-packages/mod_wsgi/server/mod_wsgi-py36.cpython-36m-x86_64-linux-gnu.so"
# WSGIPythonHome "/path-to-your-environment/"
```

Restart apache2:
```
sudo /etc/init.d/apache2 restart
```