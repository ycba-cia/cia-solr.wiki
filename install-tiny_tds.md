sudo yum install freetds\
sudo yum install epel-release  # Only if EPEL is not already enabled\
sudo yum install freetds-devel\
tsql -C\
gem 'tiny_tds', '3.2.1'\
gem install tiny_tds -- --with-freetds-dir=/etc (installed but didn’t work with bundle)\