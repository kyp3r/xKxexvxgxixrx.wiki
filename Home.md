## Jenkins

The objective is to target Jenkins and root the vm. 

# Reconnaissance

`$ nmap -T4 -A -v -p- `
`9000/tcp  open  http        Jetty winstone-2.9`
`|_http-favicon: Unknown favicon MD5: 23E8C7BD78E8CD826C5A6073B15068B1`
`| http-methods: `
`|_  Supported Methods: GET HEAD POST OPTIONS`
`| http-robots.txt: 1 disallowed entry `
`|_/`
`|_http-server-header: Jetty(winstone-2.9)`
`|_http-title: Dashboard [Jenkins]`