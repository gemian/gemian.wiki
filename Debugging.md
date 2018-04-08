## Useful tips for debugging:

Tail the dmesg logs:
```
dmesg -w
```

Tail the journal:
```
sudo journalctl -f
```

Tail just the repowerd logs:
```
sudo journalctl -f --unit=repowerd
```