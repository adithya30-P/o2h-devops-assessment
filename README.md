# O2H DevOps Assessment

## Candidate

Adithya Chowdhary

## Troubleshooting

### Scenario 1: Docker container exits immediately

Possible Reasons:
- Application crash
- Missing dependencies
- Wrong CMD
- Port conflict

Debug Commands:
- docker logs <container-id>
- docker ps -a
- docker inspect <container-id>

### Scenario 2: Application works locally but not on server

Things to Check:
- Firewall settings
- Open ports
- Environment variables
- Application logs
- Network connectivity