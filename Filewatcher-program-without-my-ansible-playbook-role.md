__Execute below playbook using python__  

```
cat filewatcher.playbook
- hosts: localhost
  become: true
  become_user: root
  gather_facts: true
  tasks:
    - name: Filewatch job.
      wait_for:
        timeout: 10
        path: "/home/bhemanth/Desktop/hemanth.dat"
        msg: Timeout
      retries: 100
      register: file_res
      changed_when: false
      until: file_res is success
```

__Execute below playbook using python3__  
```
cat filewatcher.playbook
- hosts: localhost
  become: true
  become_user: root
  gather_facts: true
  vars:
    ansible_python_interpreter: '/usr/bin/python3'

  tasks:
    - name: Filewatch job.
      wait_for:
        timeout: 10
        path: "/home/bhemanth/Desktop/hemanth.dat"
        msg: Timeout
      retries: 100
      register: file_res
      changed_when: false
      until: file_res is success
```