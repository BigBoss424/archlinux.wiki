## How to Find a Serial Number of a Laptop
I was recently asked for the Serial number of my laptop, and needed a way to retrieve it. Learned this trick from, [Cyberciti](https://www.cyberciti.biz/faq/how-to-find-serial-number-of-lenovo-laptop-from-linux/).

### Solution
* Open the terminal
* Type the following command:

''bash
sudo dmidecode -s system-serial-number
''
