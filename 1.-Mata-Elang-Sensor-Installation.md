[Back](https://github.com/fadhilyori/me-defense-center)

1. Installing Docker
   https://docs.docker.com/install/

2. Enable Docker Service
   ```
   $ sudo systemctl enable docker
   ```
   
3. Start Docker Service
   ```
   $ sudo systemctl start docker
   ```
    
4. Manage Docker as non-root user
   ```
   $ sudo usermod -aG docker $USER
   ```

5. Copy required Mata Elang Snort Sensor Installer
   
6. Add executable permission to setup.sh
   ```
   $ sudo chmod +x setup.sh
   $ sudo chmod +x update-rule.sh
   ```
   
7. Run the setup.sh script with the following command and wait until the setup finished
   ```
   $ sudo ./setup.sh
   ```
   
10. And Done

11. To Update Snort Rules use these command :
    ```
    $ sudo ./update-rule.sh
    ```

[Back](https://github.com/fadhilyori/me-defense-center)