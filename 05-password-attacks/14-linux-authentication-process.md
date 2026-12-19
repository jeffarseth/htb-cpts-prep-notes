## Linux Authentication Process

1. unzip the zip file.

```
unzip ebdc603e-28a2-4cdf-a24b-571c097eae7a.zip
```

output:
```
Archive:  ebdc603e-28a2-4cdf-a24b-571c097eae7a.zip
  inflating: passwd                  
  inflating: shadow
```

2. find martin's hash in `shadow`.

```
cat shadow | grep -i martin
```

output:
```
martin:$6$0XiU8Oe/pGpxWvdq$n6TgiYUVAXBUOO11C155Ea8nNpSVtFFVQveY6yExlOdPu99hY4V9Chi1KEy/lAluVFuVcvi8QCO1mCG6ra70A1:20015:0:99999:7:::
```

3. make a hash file for martin's password.

```
echo '$6$0XiU8Oe/pGpxWvdq$n6TgiYUVAXBUOO11C155Ea8nNpSVtFFVQveY6yExlOdPu99hY4V9Chi1KEy/lAluVFuVcvi8QCO1mCG6ra70A1' > martin-hash.txt
```

4. crack martin's password using hashcat dictionary attack.

```
hashcat -m 1800 -a 0 martin-hash.txt /usr/share/wordlists/rockyou.txt
```

`-m 1800` - linux sha-512crypt ($6$ hashes from /etc/shadow).

5. find sarah's hash in `shadow`.

```
cat shadow | grep -i sarah  
```

output:
```
sarah:$6$EBOM5vJAV1TPvrdP$LqsLyYkoGzAGt4ihyvfhvBrrGpVjV976B3dEubi9i95P5cDx1U6BrE9G020PWuaeI6JSNaIDIbn43uskRDG0U/:20017:0:99999:7:::
```

6. make a hash file for sarah's password.

```
echo '$6$EBOM5vJAV1TPvrdP$LqsLyYkoGzAGt4ihyvfhvBrrGpVjV976B3dEubi9i95P5cDx1U6BrE9G020PWuaeI6JSNaIDIbn43uskRDG0U/' > sarah-hash.txt
```

7. crack sarah's password using hashcat dictionary attack.

```
hashcat -m 1800 -a 0 sarah-hash.txt /usr/share/wordlists/rockyou.txt
```