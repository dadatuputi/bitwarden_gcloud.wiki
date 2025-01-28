# Work in progress

## Sign up 

1. Go to https://www.oracle.com/cloud/free/ and click "Start for free
![image](https://github.com/user-attachments/assets/43369034-110f-4b4a-bb68-68db2b9814ba)
1. Go through the sign-up process.
1. You will be required to add a payment verification method. However, the account you are creating will be limited to the Always Free resources.
![image](https://github.com/user-attachments/assets/13f5d339-26a1-48af-8d7e-2a94b09b63d7)
> You are in a Free Trial. When your trial is over, your account is limited to Always Free resources. Upgrade at any time.

## Create Compute Instance

1. Go to the [Compute Instances page](https://cloud.oracle.com/compute/instances)
1. Click "Create instance"
![image](https://github.com/user-attachments/assets/8e7816f8-b39c-4ffa-95ac-85e71d1585ac)
1. Give your new instance a name, such a `vaultwarden`
1. Poke around and change settings as you like, but pay attention to the following settings:
    1. `Security` - Enable "Shielded instance"
    1. `Image and shape` - click Edit and Change shape
        - `Change image` - Select Oracle Linux 9
        - `Change shape`
            - Under the "Always Free" tier, you are eligible for `3,000 OCPU hours and 18,000 GB hours per month` (please confirm at https://www.oracle.com/cloud/free/). This equates to:
                - 4 OCPUs each month (one month is up to 744 hours, 4 OCPUs is up to 2976 OCPU hours each month)
                - 24 GB RAM each month (24 GB RAM is up to 17856 GB hours each month)
            - Choose anything up to these limits - you may reserve some OCPU/RAM for another VM, as you can have two under the free tier. _I chose 1 OCPU and 4 GB RAM._
    1. `Add SSH keys` - Generate a SSH key pair using your favorite tool and submit the public key
    1. `Boot volume` - Specify a custom boot volume size. 50GB will be more than enough space for a typical Vaultwarden install - the current 'Always Free' tier includes 2 volumes and up to 200GB. 
        - (Optional) - Select "Use in-transit encryption"
1. Click 'Create'