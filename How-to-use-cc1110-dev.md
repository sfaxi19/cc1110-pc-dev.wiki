### Example for radio packets reception:
```C++
#include <cc1110-dev/BoardClient.hpp>

int main(int args, char** argv)
{
    const int DATA_SIZE = 10;
    cc1110::BoardClient client{"/dev/ttyUSB0"};

    cc1110::settings_s settings;
    cc1110::Init500kbps(settings);

    client.Configure(settings, cc1110::RADIO_MODE_RX, DATA_SIZE);

    while(true)
    {
        auto [msg, rssi, lqi] = client.ReceivePacket(500); //Receive message with waiting limit 500 ms
        printf("RECEIVED DATA: %zu bytes  RSSI: %d  LQI: %u\n", msg.size(), rssi, lqi);
    }
}
```
### Example for radio packets transmission:
```C++
#include <cc1110-dev/BoardClient.hpp>

int main(int args, char** argv)
{
    const int DATA_SIZE = 10;
    cc1110::BoardClient client{"/dev/ttyUSB1"};

    cc1110::settings_s settings;
    cc1110::Init500kbps(settings);

    client.Configure(settings, cc1110::RADIO_MODE_TX, DATA_SIZE);
    
    std::vector<uint8_t> msg(DATA_SIZE);

    for (int i = 0; i < 10; i++)
    {
    	for (auto& it : msg)
    	{
    		it = rand() % 256;
    	}

        printf("SENDING DATA: %zu bytes\n", msg.size());

    	client.SendPacket(msg, 4); //Send message 4 times
    }
}
```
### You can use the five functions of setting the RF registers out of the box:
```void cc1110::Init500kbps (settings_s & settings);``` - ***500 kb/s***<br>
```void cc1110::Init250kbps (settings_s & settings);``` - ***250 kb/s***<br>
```void cc1110::Init38kbps  (settings_s & settings);``` - ***38.4 kb/s***<br>
```void cc1110::Init2_4kbps (settings_s & settings);``` - ***2.4 kb/s***<br>
```void cc1110::Init1_2kbps (settings_s & settings);``` - ***1.2 kb/s***<br>
#### If you want to use SmartRFStudio to configure RF registers follow [this link](https://github.com/sfaxi19/cc1110-pc-dev/wiki/How-to-use-SmartRFstudio-for-configure-RF-registers).