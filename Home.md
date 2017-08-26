Notes  
cd /etc/puppetlabs/code/environments/production/modules  
puppet module generate dazswfc-ssh  

cd /etc/puppetlabs/code/environments/production/modules/ssh  
git init  
git add .  
git commit -am "Initial commit"  
git push origin master  

puppet parser validate init.pp
```
$apache = true  
if $apache {
  file { '/etc/motd': ensure  => present, content => 'Apache web server',}
} else {
  file { '/etc/motd': ensure => present, content => 'Unassigned server',}
}
```
Negative if: unless  

unless $memorytotal > 1024 {  
  $maxlcient = 300  
}  

```
$file_mode = $::operatingsystem ?{
  'debian' => '0007',
  'redhat' => '0776',
  default  => '0700',
}

file {'/tmp/readme.txt':
  ensure  => file,
  content => "Hello World\n",
  mode    => $file_mode,
}
```

```
case $Facts[::operatingsystem]{
  'centos':{ $version='1.2.3' }
  'debian':{ $version='3.4.5' }
  default: { fail("Module ${module_name} is not supported on ${::operatingsystem}") }
```