dev  
rails s -p 3001  
http://localhost:3001/home/index 


prod  
nohup bundle exec puma -C config/puma.rb > /app/cia-solr.log 2>&1 &  
http://10.5.96.187:3001/home/index  

config  
config/solr.yml  