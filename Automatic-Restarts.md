# Automatic Updates and Reboot Configuration for Container-Optimized OS

Container-Optimized OS handles automatic updates independently, but requires a reboot to apply them. This guide explains how to set up automatic reboots when updates are available.

## Setup Instructions

### 1. Get the Script
Download the [`reboot-on-update.sh`](https://github.com/dadatuputi/bitwarden_gcloud/raw/master/utilities/reboot-on-update.sh) script from the repository.

![image](https://github.com/user-attachments/assets/65719a04-8c97-49b4-b79a-7125993ab31e)

### 2. Customize Settings (Optional)
Open the script to modify these variables if needed:
- `TZ`: Your local timezone
- `TIME`: Preferred reboot time (default: 06:00 UTC)

### 3. Upload the Script
1. Open your Google Cloud Console
2. Navigate to Compute Engine
3. Launch Cloud Shell Terminal
4. Use the upload feature:
    - Click the three-dot menu and select "Upload file"
    
        ![image](https://github.com/user-attachments/assets/45169949-9b6b-46e0-9f58-b7d6fa144d53)
    - Click "Choose Files" and find `reboot-on-update.sh`
    
        ![image](https://github.com/user-attachments/assets/be0b410b-d3b1-4d45-8775-6939b65ef300)

### 4. Configure VM Startup
Apply the script to your instance:
```bash
gcloud compute instances add-metadata <instance> --metadata-from-file startup-script=reboot-on-update.sh
```

![image](https://github.com/user-attachments/assets/7b356351-9491-4243-adf9-43e1a0e4931b)


### 5. Verify Configuration
1. Check your instance details in Compute Engine Console
2. Look for the script under "Custom metadata"
![image](https://github.com/user-attachments/assets/f690cca5-9983-4a00-8f07-c45c00cae0ce)
3. Restart your VM
4. Verify the script is running:
```bash
sudo journalctl -u google-startup-scripts.service

...

-- Boot f2e728002c611111902f2b9ddf59a696 --
Jan 27 16:01:48 bitwarden systemd[1]: Starting google-startup-scripts.service...
Jan 27 16:01:54 bitwarden google_metadata_script_runner[1592]: Starting startup scripts (version 20230726.00).
Jan 27 16:01:54 bitwarden google_metadata_script_runner[1592]: Found startup-script in metadata.



bitwarden ~ $ ps aux | grep startup
root         518  0.0  0.5   7220  5856 ?        Ss   16:01   0:00 sshd: /usr/sbin/sshd -D -e [listener] 0 of 10-100 startups
root        1592  0.0  1.7 1239276 17036 ?       Ssl  16:01   0:00 /usr/bin/google_metadata_script_runner startup
root        6322  0.0  0.3   5556  3092 ?        S    16:01   0:00 sh /var/lib/google/metadata-scripts3137155146/startup-script



bitwarden ~ $ sudo cat /var/lib/google/metadata-scripts3137155146/startup-script
#!/usr/bin/env sh

# Local timezone - use the TZ database name from https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
# e.g., Etc/UTC, America/New_York, etc
TZ=Etc/UTC

# Local time to schedule reboot
TIME=06:00

SCHEDULED=$(eval "date -d 'TZ=\"$TZ\" $TIME' +%H:%M")

sleep 60 && update_engine_client --block_until_reboot_is_needed
shutdown -r $SCHEDULED
```

So, we can see that the startup script was loaded and is running. 

## Completion
The script will now monitor for pending updates and schedule reboots at your configured time when updates are available.