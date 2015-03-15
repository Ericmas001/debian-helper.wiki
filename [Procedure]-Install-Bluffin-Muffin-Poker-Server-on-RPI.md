### References:

 * [How do I run a background service written in MONO?](http://raspberrypi.stackexchange.com/questions/5148/how-do-i-run-a-background-service-written-in-mono)
 * [Raspberry Pi and Mono – Hello World!](http://logicalgenetics.com/raspberry-pi-and-mono-hello-world/)

### Required:

 * Snippet: [Setup-sudoedit](https://github.com/Ericmas001/debian-helper/wiki/%5BSnippet%5D-Setup-sudoedit)

***

#Step 1 – Install mono

```
sudo apt-get install mono-complete
```

#Step 2 – Install latest BluffinMuffin Server

```
cd /tmp
```

```
mkdir bluffin-muffin
```

```
cd bluffin-muffin
```

```
wget https://github.com/Ericmas001/bluffin-muffin/releases/download/v0.4-beta.4/BluffinMuffinServer.Beta4.2014-04-07.zip
```

```
unzip BluffinMuffinServer.Beta4.2014-04-07.zip
```

```
sudo mkdir -p /etc/BluffinMuffin/Server
```

```
sudo chmod 777 /etc/BluffinMuffin/Server
```

```
mv * /etc/BluffinMuffin/Server/
```

```
cd ..
```

```
rm -r bluffin-muffin
```

```
sudo chmod 777 /etc/BluffinMuffin/Server/*
```

#Step 3 – Start BluffinMuffin on boot

Open `/etc/rc.local`

```
sudoedit /etc/rc.local
```

Add the following line to start BluffinMuffin on boot before the `exit 0` line
```
/etc/BluffinMuffin/Server/BluffinMuffin.Server.exe -p 42042 >>/etc/BluffinMuffin/Server/log.txt &
```