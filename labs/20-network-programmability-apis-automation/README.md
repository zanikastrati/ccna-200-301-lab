# Lab 20 — Network Programmability, JSON/YAML, REST APIs & Automation

## Problem Solved (Plain Analogy)
Configuring and verifying multiple routers, switches, and controllers manually via CLI becomes error-prone and slow as a network grows. Structured data formats (JSON and YAML), REST APIs, controller architectures, and automation tools (Python, Ansible, Puppet, Chef) standardize device data and automate repetitive tasks.

## Theory & Command Breakdown
- Data Formats (JSON, YAML, XML): JSON uses curly braces {} for objects, square brackets [] for lists, and double quotes for strings; YAML relies on consistent spaces/indentation (no tabs) and dashes (-) for list items; XML uses opening/closing tags.
- Controller-Based Networking (Control Plane vs. Data Plane, Northbound vs. Southbound): The Control Plane makes routing/path/policy decisions, while the Data Plane forwards packets across interfaces. A controller centralizes control, exposes Northbound APIs to applications/orchestrators, and uses Southbound protocols/APIs toward network devices.
- REST APIs: Use HTTP/HTTPS methods (GET to read, POST to create, PUT/PATCH to update, DELETE to remove) with JSON payloads and status codes such as 200/201 (success), 400 (bad request), 401/403 (auth/permission), and 404 (not found).
- Automation Tools (Python, Ansible, Puppet, Chef): Python (e.g., Netmiko over SSH or requests over REST API) provides custom scripting flexibility; Ansible is agentless (typically SSH/API) and declarative with YAML playbooks; Puppet and Chef are configuration management tools commonly associated with agent/master or pull-style state enforcement.

## Verified Lab Baseline & Credentials
- Edge-Router (Gig0/0: 10.0.0.2, Gig0/1: 10.0.1.2, Gig0/2: 8.8.8.1, Tunnel0: 172.16.19.1/30, PM-LAB-19-QOS active): enable secret = EdgeLab#2026 | username admin (priv 15) = EdgeAdmin#2026.
- Dist-Switch-1: enable secret = Dsw1Lab#2026 | username admin (priv 15) = Dsw1Admin#2026.
- Dist-Switch-2: enable secret = Dsw2Lab#2026 | username admin (priv 15) = Dsw2Admin#2026.
- Lab 20 Files Included: devices.json and playbook.yml in labs/20-network-programmability-apis-automation/.

## JSON Example (devices.json)
```json
{
  "lab": "Lab 20 - Network Programmability, APIs & Automation",
  "devices": [
    {
      "hostname": "Edge-Router",
      "mgmt_ip": "10.0.0.2",
      "role": "edge",
      "tunnel": "Tunnel0",
      "qos_policy": "PM-LAB-19-QOS"
    },
    {
      "hostname": "Dist-Switch-1",
      "mgmt_ip": "192.168.10.2",
      "role": "distribution",
      "protocols": ["LACP", "RSTP", "HSRP"]
    },
    {
      "hostname": "Dist-Switch-2",
      "mgmt_ip": "192.168.10.3",
      "role": "distribution",
      "protocols": ["LACP", "RSTP", "HSRP"]
    }
  ]
}
```

## YAML Example (playbook.yml)
```yaml
---
- name: Lab 20 - Verify and Document Lab Devices
  hosts: lab_devices
  gather_facts: false
  vars:
    lab_name: Network Programmability, APIs & Automation
  tasks:
    - name: Show target lab nodes
      ansible.builtin.debug:
        msg:
          - 'Edge-Router (10.0.0.2) - Tunnel0 & QoS'
          - 'Dist-Switch-1 (192.168.10.2) - LACP / RSTP / HSRP'
          - 'Dist-Switch-2 (192.168.10.3) - LACP / RSTP / HSRP'
```

## Tricks & Quick Recall
1. JSON vs. YAML Syntax: JSON uses {}, [], and commas; YAML uses spaces/indentation (never tabs) and - for lists.
2. Northbound vs. Southbound APIs: Northbound connects applications/tools to the controller; Southbound connects the controller to the underlying network devices.
3. HTTP Methods & Status Codes: GET/POST/PUT/PATCH/DELETE map to read/create/update/delete; watch 200/201 vs. 400/401/403/404 in API troubleshooting.
4. Choose the Right Automation Approach: Use Python for custom logic/parsing, Ansible for agentless YAML playbooks, and understand Puppet/Chef as configuration management concepts.
