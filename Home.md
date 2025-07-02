# Ansible Inventory
`    all:
      children:
        web_server:
          children:
            us_servers:
              hosts:
                us1.com:
                  ansible_host: xyz
                  ansible_port: abc
                  ansible_connection: 
                  ansible_user: 
                  ansible_ssh_pass: 
                us2.com:
                  ansible_host: xyz
                  ansible_port: abc
                  ansible_connection: 
                  ansible_user: 
                  ansible_ssh_pass: 
            eu_servers:
              hosts:
                eu1.com:
                  ansible_host: xyz
                  ansible_port: abc
                  ansible_connection: 
                  ansible_user: 
                  ansible_ssh_pass: 
                eu2.com:
                  ansible_host: xyz
                  ansible_port: abc
                  ansible_connection: 
                  ansible_user: 
                  ansible_ssh_pass: 
`
