If you want to configure any file which need to keep a watch of file.  

You can add the full path in variable file_watcher_path.  

**cat fwr.playbook**  
```
---
- hosts: localhost
  become: yes
  vars:
    file_watcher_path: /home/bhemanth/Desktop/hemanh.dat
    max_run_time: 2
  roles:
    - hemanth22.filewatcher
```

**Output:** 

```
$ ansible-playbook fwr.playbook -v
Using /etc/ansible/ansible.cfg as config file
[WARNING]: provided hosts list is empty, only localhost is available. Note that the implicit localhost does not match 'all'


PLAY [localhost] **********************************************************************************************************************

TASK [Gathering Facts] ****************************************************************************************************************
ok: [localhost]

TASK [hemanth22.filewatcher : Filewatch job.] *****************************************************************************************
ok: [localhost] => changed=false 
  attempts: 1
  elapsed: 0
  gid: 1000
  group: bhemanth
  match_groupdict: {}
  match_groups: []
  mode: '0664'
  owner: bhemanth
  path: /home/bhemanth/Desktop/hemanth.dat
  port: null
  search_regex: null
  secontext: unconfined_u:object_r:user_home_t:s0
  size: 0
  state: file
  uid: 1000

PLAY RECAP ****************************************************************************************************************************
localhost                  : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```