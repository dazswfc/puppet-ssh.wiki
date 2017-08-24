cd /etc/puppetlabs/code/environments/production/modules  
puppet module generate dazswfc-ssh  

cd /etc/puppetlabs/code/environments/production/modules/ssh  
git init  
git add .  
git commit -am "Initial commit"  
git push origin master  

puppet parser validate init.pp