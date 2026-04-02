export EDITOR=“vi”\
bin/rails credentials:edit --environment development\
&nbsp;&nbsp;&nbsp;&nbsp; add passwords (dev prod same)\
Adding config/credentials/development.key to store the encryption key: 7b\
bin/rails credentials:edit --environment production\
&nbsp;&nbsp;&nbsp;&nbsp; add passwords (dev prod same)\
&nbsp;&nbsp;&nbsp;&nbsp; add secret_key_base\
Adding config/credentials/production.key to store the encryption key: 64\
Pull request fixenvvars\
&nbsp;&nbsp;&nbsp;&nbsp; adds\
&nbsp;&nbsp;&nbsp;&nbsp; Rails.application.credentials[x] to all the places\
&nbsp;&nbsp;&nbsp;&nbsp; database.yml sslca dev/prod \
For dev (redo)\
&nbsp;&nbsp;&nbsp;&nbsp; rm config/credentials/development.yml.enc config/credentials/development.key\
&nbsp;&nbsp;&nbsp;&nbsp; bin/rails credentials:edit --environment development\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; add all the passwords\
For prod\
Export RAILS_MASTER_KEY=64\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; bash (sourced by bash_profile) in production\

**for production:**\
must have RAILS_MASTER_KEY in .bashrc\
must have used bin/rails credentials:edit --environment production to add passwords\
must have committed the credentials/production.yml/enc\
export EDITOR=“vi”\
bin/rails credentials:show --environment production\
DB1PW: **\
TMSPW: **\
#TMSPW: **\ 
CIAINDEX2: **\
CIAINDEX5: **\
ASPW: **\
PW1: **\
secret_key_base: **\ 