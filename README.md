# ansible-tasks
1. Scheduled Tasks
Create a playbook /home/automation/plays/regular_tasks.yml that runs on servers in the proxy host group and does the following:

DoD
- A root crontab record is created that runs every hour.
- The cron job appends the file /var/log/time.log with the output from the date command.

2. Software Repositories
Create a playbook /home/automation/plays/repository.yml that runs on servers in the database host group and does the following:

DoD
- A YUM repository file is created.
- The name of the repository is mysql80-community.
- The description of the repository is “MySQL 8.0 YUM Repo”.
- Repository baseurl is http://repo.mysql.com/yum/mysql-8.0-community/el/8/x86_64/.
- Repository GPG key is at http://repo.mysql.com/RPM-GPG-KEY-mysql.
- Repository GPG check is enabled.
- Repository is enabled.

3.Create and Work with Roles
Create a role called sample-apache and store it in /home/automation/plays/roles. The role should satisfy the following requirements:

DoD
- The httpd, mod_ssl and php packages are installed. Apache service is running and enabled on boot.
- Firewall is configured to allow all incoming traffic on HTTP port TCP 80 and HTTPS port TCP 443.
- Apache service should be restarted every time the file /var/www/html/index.html is modified.
- A Jinja2 template file index.html.j2 is used to create the file /var/www/html/index.html with the following content: The address of the server is: IPV4ADDRESS. IPV4ADDRESS is the IP address of the managed node.
Create a playbook /home/automation/plays/apache.yml that uses the role and runs on hosts in the webservers host group.

4.Download Roles From Ansible Galaxy and Use Them
Use Ansible Galaxy to download and install geerlingguy.haproxy role in /home/automation/plays/roles.

Create a playbook /home/automation/plays/haproxy.yml that runs on servers in the proxy host group and does the following:

DoD
- Use geerlingguy.haproxy role to load balance request between hosts in the webservers host group.
- Use roundrobin load balancing method.
- HAProxy backend servers should be configured for HTTP only (port 80).
- Firewall is configured to allow all incoming traffic on port TCP 80.
If your playbook works, then doing “curl http://ansible2.hl.local/” should return output from the web server (see Create and Work with Roles). Running the command again should return output from the other web server.

5.Work with Ansible Facts
Create a playbook /home/automation/plays/facts.yml that runs on hosts in the database host group and does the following:

DoD
- A custom Ansible fact server_role=mysql is created that can be retrieved from ansible_local.custom.sample_exam when using Ansible setup module.

6.Create and Use Templates to Create Customised Configuration Files
Create a playbook /home/automation/plays/server_list.yml that does the following:

DoD
- Playbook uses a Jinja2 template server_list.j2 to create a file /etc/server_list.txt on hosts in the database host group.
- The file /etc/server_list.txt is owned by the automation user.
- File permissions are set to 0600.
- SELinux file label should be set to net_conf_t.
- The content of the file is a list of FQDNs of all inventory hosts.
After running the playbook, the content of the file /etc/server_list.txt should be the following:

ansible2.hl.local
ansible3.hl.local
ansible4.hl.local
ansible5.hl.local
Note: if the FQDN of any inventory host changes, re-running the playbook should update the file with the new values.
