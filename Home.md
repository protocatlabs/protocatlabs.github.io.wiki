# Setting Up Github Pages

1. Go Settings, Add custom domain `protocatlabs.com`
2. Add the following `A Records` in your domain provider DNS configuration. Host is `@`. Check the github website for the latest records
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```
3. Add CNAME `protocatlabs.github.io` with host `www`
4. Wait till changes go through, can take up to 24 hours. Then `enforce https` in the settings
