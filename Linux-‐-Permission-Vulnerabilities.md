# 🔒 Linux Permission Vulnerabilities - Technical Journal

**Author:** Andrei Gorlitsky  
**Course:** SEC-335  
**Date:** April 2025

---

## ✅ Deliverable 1: Compile and Execute `effective_user`

### Code Used:
```c
#include <stdio.h>
#include <unistd.h>
#include <pwd.h>

int main(void) {
    uid_t uid = geteuid();
    struct passwd *pw = getpwuid(uid);
    if (pw)
        printf("Effective user: %s\n", pw->pw_name);
    else
        printf("User not found\n");
    return 0;
}
```

### Commands Used:
```bash
gcc effective_user.c -o effective_user
./effective_user
sudo ./effective_user
```

---

## ✅ Deliverable 2: Octal Permissions

### Commands Used:
```bash
ls -l effective_user
stat effective_user
```

I confirmed the octal permissions of the file to be `755` (`rwxr-xr-x`).

---

## ✅ Deliverable 3: Change Ownership and Set SUID Bit

### Commands Used:
```bash
sudo chown root:root effective_user
sudo chmod u+s effective_user
ls -l effective_user
./effective_user
```

The permission changed to `-rwsr-xr-x`, confirming the SUID bit is set.

---

## ✅ Deliverable 4: Search for SUID Programs on Kali

### Command Used:
```bash
find / -type f -perm -4000 2>/dev/null
```

This listed SUID binaries like `/usr/bin/passwd`, `/usr/bin/sudo`, and our own `effective_user`.

---

## ✅ Deliverable 5: Hidden SUID Program on Rocky (10.0.17.200)

### SSH Access:
```bash
ssh andrei.gorlitsky@10.0.17.200
```

### Command Used:
```bash
find / -type f -perm -4000 -name 'b*' 2>/dev/null
```

### Output:
```
/usr/bin/booger
```

---

## ✅ Deliverable 6: Create and Find a World-Writable File (No sudo)

Since I did not have `sudo` privileges on Rocky, I created the file in `/tmp`:

### Commands Used:
```bash
touch /tmp/worldwrite.txt
chmod 777 /tmp/worldwrite.txt
find /tmp -type f -perm -o=w 2>/dev/null
```

### Output:
```
/tmp/worldwrite.txt
```

---

## ✅ Deliverable 7: Hidden World-Writable File on Rocky

### Command Used:
```bash
find / -path /proc -prune -o -path /sys -prune -o -type f -perm -o=w -name 's*' -print 2>/dev/null
```

### Output:
```
/usr/share/games/solitaire
```

---

## ✅ Deliverable 8: Documentation Summary

### SUID Hunting Techniques:
- Use `find / -type f -perm -4000` to locate all SUID binaries
- Use `-name 'b*'` to find specific targets
- Use `grep` to filter results:

```bash
find / -type f -perm -4000 2>/dev/null | grep -i '/b'
```

### World-Writable Hunting Techniques:
- Use `find / -type f -perm -o=w` to locate globally writable files
- Exclude `/proc` and `/sys` to avoid noise:

```bash
find / -path /proc -prune -o -path /sys -prune -o -type f -perm -o=w -print 2>/dev/null
```

- To search for specific filenames:

```bash
find / -path /proc -prune -o -path /sys -prune -o -type f -perm -o=w -name 's*' -print 2>/dev/null
```

These techniques are useful for identifying privilege escalation vectors and misconfigurations on Linux systems.
