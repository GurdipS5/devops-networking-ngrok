# ngrok DevOps Tunnels Configuration

[![ngrok](https://img.shields.io/badge/ngrok-v3-1F1E37?style=for-the-badge&logo=ngrok)](https://ngrok.com)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![YAML](https://img.shields.io/badge/config-YAML-red?style=for-the-badge&logo=yaml)](ngrok.yml)
[![Security](https://img.shields.io/badge/security-WAF%20enabled-success?style=for-the-badge&logo=security)](ngrok.yml)

Secure ngrok tunnel configuration for exposing Octopus Deploy and TeamCity servers with built-in Web Application Firewall (WAF) protection.

## 🚀 Features

- **Custom Domains**: Professional subdomains (`octopus.gssira.com`, `teamcity.gssira.com`)
- **IP Whitelisting**: Restrict access to specific CIDR ranges
- **Rate Limiting**: Prevent abuse with configurable request limits
- **WAF Protection**: Built-in security rules against common attacks:
  - SQL Injection prevention
  - Path traversal detection
  - Suspicious User-Agent blocking
- **HTTPS Enforcement**: Automatic SSL/TLS encryption
- **Custom Headers**: Security policy headers for enhanced protection

## 📋 Prerequisites

### Required
- ngrok account with **Pro plan or higher** (for custom domains and advanced features)
- ngrok CLI v3.x installed
- Custom domains configured in ngrok dashboard:
  - `octopus.gssira.com`
  - `teamcity.gssira.com`
- Cloud Edges configured (if using edge labels):
  - `octopus-edge`
  - `teamcity-edge`

### Services
- Octopus Deploy running on port `8080`
- TeamCity running on port `8111`

## 🔧 Installation

1. **Clone this repository**
   ```bash
   git clone <your-repo-url>
   cd <repo-directory>
   ```

2. **Update the configuration**
   
   Edit `ngrok.yml` and replace:
   - `<YOUR_NGROK_AUTHTOKEN>` with your actual authtoken from [ngrok dashboard](https://dashboard.ngrok.com/get-started/your-authtoken)
   - `81.2.69.0/24` with your office/VPN IP range

3. **Copy to ngrok config directory**
   ```bash
   # Linux/macOS
   cp ngrok.yml ~/.config/ngrok/ngrok.yml
   
   # Windows
   copy ngrok.yml %USERPROFILE%\.ngrok2\ngrok.yml
   ```

## 🎯 Usage

### Start Both Tunnels
```bash
ngrok start --all
```

### Start Individual Tunnels
```bash
# Octopus Deploy only
ngrok start octopus

# TeamCity only
ngrok start teamcity
```

### Verify Tunnel Status
```bash
ngrok tunnel list
```

## 🛡️ Security Configuration

### IP Restriction
Access is restricted to the following CIDR range:
- `81.2.69.0/24` - Office/VPN network

**To add more IP ranges:**
```yaml
ip_restriction:
  allow_cidrs:
    - "81.2.69.0/24"
    - "203.0.113.0/24"  # Add additional ranges
```

### Rate Limiting

| Service | Average Rate | Burst Rate |
|---------|--------------|------------|
| Octopus | 20 req/s | 50 req/s |
| TeamCity | 10 req/s | 30 req/s |

### WAF Rules

The configuration includes protection against:

1. **SQL Injection**
   - Blocks keywords: `SELECT`, `UNION`, `DROP`, `INSERT`, `DELETE`, `UPDATE`
   - Returns: `403 Forbidden`

2. **Path Traversal**
   - Blocks patterns: `../`, `%2e%2e/`
   - Returns: `403 Forbidden`

3. **Suspicious User-Agents**
   - Blocks: `sqlmap`, `nmap`, `curl`, `wget`
   - Returns: `403 Forbidden`

## 📊 Tunnel Configuration

### Octopus Deploy
- **URL**: https://octopus.gssira.com
- **Local Port**: 8080
- **Protocol**: HTTP → HTTPS
- **Rate Limit**: 20 req/s (burst: 50)

### TeamCity
- **URL**: https://teamcity.gssira.com
- **Local Port**: 8111
- **Protocol**: HTTP → HTTPS
- **Rate Limit**: 10 req/s (burst: 30)

## 🔍 Monitoring

ngrok provides a local inspection interface at:
- **URL**: http://localhost:4040
- **Features**: Request inspection, replay, and statistics

*Note: Inspection is disabled in production tunnels for performance*

## 🐛 Troubleshooting

### Tunnel fails to start
- Verify your authtoken is correct
- Ensure custom domains are registered in ngrok dashboard
- Check that Cloud Edges are configured (if using labels)
- Confirm your ngrok plan supports the features used

### Access denied (403)
- Verify your IP address is in the allowed CIDR range
- Check WAF rules aren't blocking legitimate requests
- Review ngrok logs: `ngrok diagnose`

### Rate limiting issues
- Adjust `average_rate` and `burst_rate` values
- Monitor traffic patterns at http://localhost:4040
- Consider upgrading ngrok plan for higher limits

## 📝 Configuration Reference

```yaml
version: 3                    # ngrok config version
authtoken: <token>           # Your ngrok authtoken
metadata: "Description"      # Optional tunnel metadata
tunnels:                     # Tunnel definitions
  tunnel-name:
    proto: http|tcp|tls      # Protocol
    addr: port               # Local port
    hostname: domain         # Custom domain
    schemes: [https]         # Force HTTPS
    ip_restriction:          # IP whitelisting
    rate_limit:              # Request limiting
    transforms:              # WAF rules
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Resources

- [ngrok Documentation](https://ngrok.com/docs)
- [ngrok v3 Configuration](https://ngrok.com/docs/agent/config/)
- [ngrok Cloud Edges](https://ngrok.com/docs/cloud-edge/)
- [Octopus Deploy](https://octopus.com/)
- [TeamCity](https://www.jetbrains.com/teamcity/)

## ⚠️ Important Notes

- **Never commit your authtoken** to version control
- Use environment variables or secret management for sensitive data
- Regularly rotate your ngrok authtoken
- Review and update IP whitelists periodically
- Monitor tunnel usage and adjust rate limits as needed

---

**Made with ❤️ for secure DevOps tunneling**
