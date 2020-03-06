### Basic Function

Basically, this is the shortcut and batch scripted file version of a popular WiFi password manager viewing method using the command prompt. This is how it works...

```bash
netsh wlan show profiles
```

When you use this tool, you are able to extract the WiFi passwords stored on the target machine in just seconds.

### Methods

* ``netsh wlan show profiles`` - To harvest wireless interface information.
* ``findstr`` - To extract the information from ``netsh wlan`` and save it as a text file.

### Process

1. The tool will harvest the information by using ``netsh wlan show profiles`` and will be captured by ``findstr`` and save it as a text file.
2. The tool will create ``temp.txt`` to temporarily store the captured wireless interface information. This will be used to output what information has been captured.
3. In automated mode, the tool will create another temporary file called ``helper.bat`` and this file will create another file called ``final.txt`` and this file is the final file to be used to create the ``creds.txt`` which is the final file that the tool will create.

---

> **FAQ**: Why you don't use the built-in ``netsh wlan`` export command?

> I'm aware of that command, the only reason why I use ``findstr`` instead of that command is that to make the tool more user-level that does not require any admin rights. For example, if you are about to use the tool in a machine that you don't own then you're not able to use the tool. Got the idea? If the tool does not require admin rights then we can avoid the UAC prompt and we can use the tool more efficiently, the command ``netsh wlan show profiles`` does not require admin rights that's why we can still use that and capture the data and save it to file using the ``findstr`` command. Brilliant?

---

Visit [FAQ section](https://github.com/WarenGonzaga/wifi-passview/wiki/Frequently-Asked-Questions) for more information.


