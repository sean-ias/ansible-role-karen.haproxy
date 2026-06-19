Ansible Role: HAProxy
=========
Installs HAProxy on RedHat/CentOS and Debian/Ubuntu Linux servers.

**Note**: This role _officially_ supports HAProxy versions 1.4 or 1.5. Future versions may require some rework.

Requirements
------------
* Ansible 2.2+ installed on the control machine.

Role Variables
--------------

Available variables are listed below, along with default values (see `defaults/main.yml`):

    haproxy_socket: /var/lib/haproxy/stats

The socket through which HAProxy can communicate (for admin purposes or statistics). To disable/remove this directive, set `haproxy_socket: ''` (an empty string).

    haproxy_chroot: /var/lib/haproxy

The jail directory where chroot() will be performed before dropping privileges. To disable/remove this directive, set `haproxy_chroot: ''` (an empty string). Only change this if you know what you're doing!

    haproxy_user: haproxy
    haproxy_group: haproxy

The user and group under which HAProxy should run. Only change this if you know what you're doing!

    haproxy_frontend_name: 'hafrontend'
    haproxy_frontend_bind_address: '*'
    haproxy_frontend_port: 80
    haproxy_frontend_mode: 'http'

HAProxy frontend configuration directives.

    frontends:
        - name: front1
          haproxy_frontend_bind_address: "192.168.0.1"
          haproxy_frontend_port: 8080
          haproxy_frontend_mode: 'tcp'
          backend_name: "backend-1"
        - name: front2
          haproxy_frontend_bind_address: "192.168.0.1"
          haproxy_frontend_port: 80
          haproxy_frontend_mode: 'http'
          backend_name: "backend-2"


HAProxy backend configuration directives.

    backends:      
      - name: backend-1
        haproxy_backend_name: 'backend-1'
        haproxy_backend_mode: 'tcp'
        haproxy_backend_balance_method: 'roundrobin'
        haproxy_backend_servers:
          - name: prod-k8s-1
            address: 192.168.10.1:8080
      - name: backend-2
        haproxy_backend_name: 'backend-2'
        haproxy_backend_mode: 'http'
        haproxy_backend_balance_method: 'roundrobin'
        haproxy_backend_servers:
          - name: ingress-k8s-1
            address: 192.168.10.2:80

A list of backend servers (name and address) to which HAProxy will distribute requests.

    haproxy_connect_timeout: 5000
    haproxy_client_timeout: 50000
    haproxy_server_timeout: 50000

HAProxy default timeout configurations.

    haproxy_global_vars:
      - 'ssl-default-bind-ciphers ABCD+KLMJ:...'
      - 'ssl-default-bind-options no-sslv3'

A list of extra global variables to add to the global configuration section inside `haproxy.cfg`.

Monitoring / stats page

    haproxy_monitoring_enable: true
    haproxy_monitoring_bind_address: "127.0.0.1"
    haproxy_monitoring_port: 8484
    haproxy_monitoring_uri: /
    haproxy_monitoring_refresh: 10
    haproxy_monitoring_auth: true
    haproxy_monitoring_user: admin
    haproxy_monitoring_password: admin

Renders a `listen stats` block. Auth is emitted only when both user and password are set and `haproxy_monitoring_auth` is true.

Reliability tuning (optional, left undefined = HAProxy defaults)

    haproxy_redispatch: true      # option redispatch
    haproxy_retries: 3            # retries N
    haproxy_tunnel_timeout: 1h    # timeout tunnel (websockets / long-lived conns)
    haproxy_queue_timeout: 30s    # timeout queue

Advanced frontend options (per item in `frontends`)

    frontends:
      - name: web
        haproxy_frontend_name: web
        haproxy_frontend_bind_address: "{{ haproxy_keepalived_vip }}"
        haproxy_frontend_port: 443
        haproxy_frontend_mode: http
        bind_options: "ssl crt /etc/ssl/site.pem"   # appended to the bind line
        extra_options:                               # raw lines, verbatim
          - "option forwardfor"
        acls:                                        # acl <body>
          - "is_api path_beg /api"
        use_backends:                                # use_backend <body>
          - "backend-api if is_api"
        backend_name: backend-web                    # default_backend (optional)

Advanced backend options (per item in `backends`)

    backends:
      - name: backend-api
        haproxy_backend_name: backend-api
        haproxy_backend_mode: http
        haproxy_backend_balance_method: roundrobin
        haproxy_backend_httpchk_send: "meth GET uri /health"  # implies option httpchk
        haproxy_backend_httpchk_expect: "status 200"
        # or, simpler:  haproxy_backend_httpchk: 'HEAD / HTTP/1.1\r\nHost:localhost'
        haproxy_backend_default_server: "check inter 2s fall 3 rise 2"  # overrides default
        haproxy_backend_cookie: true                 # emit per-server cookie (default true)
        haproxy_backend_servers:
          - name: api-1
            address: 192.168.10.1:8080
            options: "weight 100 maxconn 200"        # appended to the server line

Keepaleived variables

    haproxy_keepalived_enable: true
    haproxy_keepalived_interface: eth0
    haproxy_keepalived_state: BACKUP
    haproxy_keepalived_priority: 100
    haproxy_keepalived_virtual_router_id: 70
    haproxy_keepalived_advert_int: 2
    haproxy_keepalived_auth_pass: secretheare
    haproxy_keepalived_vip: ""
    haproxy_vip_interface: eth0 

![Demo](assets/haproxy-with-keepalived.gif)


Dependencies
--------------

None.

Example Playbook
--------------

    - hosts: balancer
      sudo: yes
      roles:
        - { role: karen.haproxy }

License
--------------

This role is licensed under the MIT License.

Author Information
--------------

This role was created in 2023 by Abbos Pulatov
