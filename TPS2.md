`hosts.yml`

`- hosts: all`
  `gather_facts: true`
  `tasks:`
  `- name: print ansible variables`
    `debug:`
       `msg: "{{inventory_hostname}} {{ ansible_hostname }} {{ansible_distribution}}.{{ansible_distribution_version}}"`
`#      var: '{{ item }}'`
`#    with_items:`
`#     - ansible_hostname`
`#     - ansible_os_family`
`#     - ansible_lsb.description`
`#     - ansible_distribution`
`#     - ansible_distribution_version`
`#     - ansible_default_ipv4.address`

ansible-playbook  -i hosts -l ubuntu hosts.yml -u vagrant  | tee test.txt

sed -e '/^PLAY\|^TASK\|^ok\|changed/d' -e 's/\+\|*\+\|\[\|\]\|{\|\}\|\"\|\:\|\,\|=\|>//g' test.txt |uniq

