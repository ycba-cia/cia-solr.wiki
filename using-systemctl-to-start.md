https://access.redhat.com/sites/default/files/attachments/12052018_systemd_6.pdf \

sudo vi /etc/systemd/system/cia-solr.service\
sudo systemctl edit cia-solr.service (test only, doesn't commit)\
sudo systemctl edit --full cia-solr.service\

[Unit]\
Description=Puma HTTP Server for CIA Solr\
After=network.target\

[Service]\
WorkingDirectory=/app/prod-cia-solr/cia-solr\
ExecStart=/bin/bash -lc 'bundle exec puma -C config/puma.rb'\
User=ermadmix\
Group=ermadmix\
Restart=always\

[Install]\
WantedBy=multi-user.target\

https://damuz91.medium.com/setting-up-puma-as-a-service-in-systemd-in-ubuntu-18-9d2c1fe774e4\
If case someone else experiences a similar problem - I had to change `daemonize true` to `daemonize false` in `puma.rb` file. Before the change, I couldn’t make it work. The service was in an infinite restart loop.\

config/puma.rb\
daemonize false\
https://github.com/ycba-cia/cia-solr/commit/9f06034d329dd6364586ef0101b5080a1f901000
