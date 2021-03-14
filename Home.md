/* WiFi station Example

   This example code is in the Public Domain (or CC0 licensed, at your option.)

   Unless required by applicable law or agreed to in writing, this
   software is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
   CONDITIONS OF ANY KIND, either express or implied.
*/
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "freertos/event_groups.h"
#include "esp_system.h"
#include "esp_wifi.h"
#include "esp_event.h"
#include "esp_log.h"
#include "nvs_flash.h"

#include "lwip/err.h"
#include "lwip/sys.h"

/* The examples use WiFi configuration th

   If you'd rather not, just change the below entries to strings with
   the config you want - ie #define EXAMPLE_WIFI_SSID "mywifissid"
*/
#define EXAMPLE_ESP_WIFI_SSID      "mywifissid"
#define EXAMPLE_ESP_WIFI_PASS      "pass"
#define EXAMPLE_ESP_MAXIMUM_RETRY  1
#define PKT2SEND probe_req

/* FreeRTOS event group to signal when we are connected*/
static EventGroupHandle_t s_wifi_event_group;

/* The event group allows multiple bits for each event, but we only care about two events:
 * - we are connected to the AP with an IP
 * - we failed to connect after the maximum amount of retries */
#define WIFI_CONNECTED_BIT BIT0
#define WIFI_FAIL_BIT      BIT1

static const char *TAG = "wifi station";

static int s_retry_num = 0;


static const char probe_req[] = {
		 /*IEEE 802.11 Probe Request*/
		 0x40, 0x00, //Frame Control version=0 type=0(management)  subtype=100 (probe request)
		 0x00, 0x00, //Duration
		 0x99, 0x99, 0x99, 0x99, 0x99, 0x99, //A1 Destination address  broadcast
		 0x46, 0x49, 0x46, 0x44, 0x44, 0x44, //A2 Source address (STA Mac i.e. transmitter address)
		 0xff, 0xff, 0xff, 0xff, 0xff, 0xff, //A3 BSSID
		 0x40, 0x9e, //sequence number (This would be overwritten if 'en_sys_seq' is set to true in fn call esp_wifi_80211_tx )

		 /*IEEE 802.11 Wireless Management*/
		 	 /*Tagged Paramneters*/
		 	 	 /*Tag: SSID parameter set: Wildcard SSID*/
		 	 	 0x00,	//wlan.tag.number => 0
				 0x00,	//wlan.tag.length

				 /*Tag: Supported Rates 5.5(B), 11(B), 1(B), 2(B), 6, 12, 24, 48, [Mbit/sec]*/
				 0x01,	//wlan.tag.number => 1
				 0x08,	//wlan.tag.length => 8
				 0x8b,	//Supported Rates: 5.5(B) (0x8b)	(wlan.supported_rates)
				 0x96,	//Supported Rates: 11(B) (0x96)		(wlan.supported_rates)
				 0x82,	//Supported Rates: 1(B) (0x82)		(wlan.supported_rates)
				 0x84,	//Supported Rates: 2(B) (0x84)		(wlan.supported_rates)
				 0x0c,	//Supported Rates: 6 (0x0c)			(wlan.supported_rates)
				 0x18,	//Supported Rates: 12 (018)			(wlan.supported_rates)
				 0x30,	//Supported Rates: 24 (0x30)		(wlan.supported_rates)
				 0x60,	//Supported Rates: 48 (0x60)		(wlan.supported_rates)

				 /*Tag: Extended Supported Rates 54, 9, 18, 36, [Mbit/sec]*/

				 0x32,	//wlan.tag.number => 50
				 0x04,	//wlan.tag.length => 4
				 0x6c,	//Extended Supported Rates: 54 (0x6c)	(wlan.extended_supported_rates)
				 0x12,	//Extended Supported Rates: 9 (0x12)	(wlan.extended_supported_rates
				 0x24,	//Extended Supported Rates: 18 (0x24)	(wlan.extended_supported_rates
				 0x48,	//Extended Supported Rates: 36 (0x48)	(wlan.extended_supported_rates

				 /*0x83, 0x2d, 0xbe, 0xce*/ //Frame check sequence: 0x1b8026b0 [unverified] (wlan.fcs)
};







static void event_handler(void* arg, esp_event_base_t event_base,
                                int32_t event_id, void* event_data)
{
    if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_START) {
        esp_wifi_connect();
    } else if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_DISCONNECTED) {
        if (s_retry_num < EXAMPLE_ESP_MAXIMUM_RETRY) {
            esp_wifi_connect();
            s_retry_num++;
            ESP_LOGI(TAG, "retry to connect to the AP");
        } else {
            xEventGroupSetBits(s_wifi_event_group, WIFI_FAIL_BIT);
        }
        ESP_LOGI(TAG,"connect to the AP fail");
    } else if (event_base == IP_EVENT && event_id == IP_EVENT_STA_GOT_IP) {
        ip_event_got_ip_t* event = (ip_event_got_ip_t*) event_data;
        ESP_LOGI(TAG, "got ip:" IPSTR, IP2STR(&event->ip_info.ip));
        s_retry_num = 0;
        xEventGroupSetBits(s_wifi_event_group, WIFI_CONNECTED_BIT);
    }
}


void send_probe() {

esp_err_t err_code;

err_code = esp_wifi_80211_tx(ESP_IF_WIFI_STA, PKT2SEND, sizeof(PKT2SEND), true);

vTaskDelay(1000 / portTICK_PERIOD_MS);


// check if the ERR is memory related
if(err_code == ESP_OK)
{
	//printf("done\n");
	ESP_LOGI(TAG, "sent probe..");
} else {
	ESP_LOGI(TAG, "ERR probe..");

}
}




void wifi_init_sta(void)
{
    s_wifi_event_group = xEventGroupCreate();

    ESP_ERROR_CHECK(esp_netif_init());

    ESP_ERROR_CHECK(esp_event_loop_create_default());
    esp_netif_create_default_wifi_sta();

    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    ESP_ERROR_CHECK(esp_wifi_init(&cfg));

    esp_event_handler_instance_t instance_any_id;
    esp_event_handler_instance_t instance_got_ip;
    ESP_ERROR_CHECK(esp_event_handler_instance_register(WIFI_EVENT,
                                                        ESP_EVENT_ANY_ID,
                                                        &event_handler,
                                                        NULL,
                                                        &instance_any_id));
    ESP_ERROR_CHECK(esp_event_handler_instance_register(IP_EVENT,
                                                        IP_EVENT_STA_GOT_IP,
                                                        &event_handler,
                                                        NULL,
                                                        &instance_got_ip));
	wifi_config_t wifi_config = {
        .sta = {
            .ssid = "jindal_good_night",
            .password = "tacotaco",
            /* Setting a password implies station will connect to all security modes including WEP/WPA.
             * However these modes are deprecated and not advisable to be used. Incase your Access point
             * doesn't support WPA2, these mode can be enabled by commenting below line */
			.channel = 1,
	     .threshold.authmode = WIFI_AUTH_OPEN,

            .pmf_cfg = {
                .capable = true,
                .required = false,
            },
        }
    };


    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_STA) );
    ESP_ERROR_CHECK(esp_wifi_set_config(ESP_IF_WIFI_STA, &wifi_config) );
    ESP_ERROR_CHECK(esp_wifi_start() );

    ESP_LOGI(TAG, "wifi_init_sta finished.");

    /* Waiting until either the connection is established (WIFI_CONNECTED_BIT) or connection failed for the maximum
     * number of re-tries (WIFI_FAIL_BIT). The bits are set by event_handler() (see above) */
    EventBits_t bits = xEventGroupWaitBits(s_wifi_event_group,
            WIFI_CONNECTED_BIT | WIFI_FAIL_BIT,
            pdFALSE,
            pdFALSE,
            portMAX_DELAY);

    /* xEventGroupWaitBits() returns the bits before the call returned, hence we can test which event actually
     * happened. */
    if (bits & WIFI_CONNECTED_BIT) {
        ESP_LOGI(TAG, "connected to ap SSID:%s password:%s",
                 EXAMPLE_ESP_WIFI_SSID, EXAMPLE_ESP_WIFI_PASS);
    } else if (bits & WIFI_FAIL_BIT) {
        ESP_LOGI(TAG, "Failed to connect to SSID:%s, password:%s",
                 EXAMPLE_ESP_WIFI_SSID, EXAMPLE_ESP_WIFI_PASS);
    } else {
        ESP_LOGE(TAG, "UNEXPECTED EVENT");
    }
    
    /* The event will not be processed after unregister */
    ESP_ERROR_CHECK(esp_event_handler_instance_unregister(IP_EVENT, IP_EVENT_STA_GOT_IP, instance_got_ip));
    ESP_ERROR_CHECK(esp_event_handler_instance_unregister(WIFI_EVENT, ESP_EVENT_ANY_ID, instance_any_id));



//    err_code = esp_wifi_80211_tx(ESP_IF_WIFI_STA, PKT2SEND, sizeof(PKT2SEND), true);

//    vTaskDelay(200 / portTICK_PERIOD_MS);

   


    vEventGroupDelete(s_wifi_event_group);
}




void app_main(void)
{
    //Initialize NVS
    esp_err_t ret = nvs_flash_init();
    if (ret == ESP_ERR_NVS_NO_FREE_PAGES || ret == ESP_ERR_NVS_NEW_VERSION_FOUND) {
      ESP_ERROR_CHECK(nvs_flash_erase());
      ret = nvs_flash_init();
    }
    ESP_ERROR_CHECK(ret);

    ESP_LOGI(TAG, "ESP_WIFI_MODE_STA");
    // wifi_init_sta();

int ctr = 0;
	while(ctr < 100) {
	// send_probe();
	wifi_init_sta();
	ctr+= 1;
	printf("ctr = %d\n", ctr);
	}

}






