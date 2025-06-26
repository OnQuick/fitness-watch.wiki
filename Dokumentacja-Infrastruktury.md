## Opis:
Ten moduł Terraform tworzy pełną infrastrukturę w chmurze Azure do obsługi systemu IoT, który zbiera dane telemetryczne z opaski sportowej (takie jak tętno, liczba kroków, kalorie). Dane są przesyłane do Azure IoT Hub, a następnie kierowane do Storage Account w postaci plików JSON.


## Zasoby tworzone przez Terraform(main.tf):

**azurerm_resource_group:** Grupa zasobów, kontener dla pozostałych elementów infrastruktury

**azurerm_iothub**: Azure IoT Hub w darmowej wersji (F1), do komunikacji z urządzeniami IoT

**azurerm_storage_account**: Konto storage dla danych wyjściowych (telemetria)

**azurerm_storage_container**: Kontener blob, do przechowywania danych w formacie JSON

**azurerm_iothub_endpoint_storage_container**: Endpoint IoT Hub, który zapisuje dane do kontenera blob

**azurerm_iothub_route**: Reguła routingu, która przekazuje wiadomości z urządzeń do endpointu

**azurerm_iothub_shared_access_policy**: Polityka dostępu SAS, wykorzystywana przez klienta (np. Python MQTT)


## Zmienne wejściowe (z pliku variables.tf):

**resource_group_name** (domyślnie: iot-terraform-rg): Nazwa grupy zasobów

**location** (domyślnie: uksouth): Region Azure

**iot_hub_name** (domyślnie: tf-iot): Bazowa nazwa IoT Hub (dodawany jest losowy sufiks)

**storage_account_name** (domyślnie: tfstg): Bazowa nazwa Storage Account (dodawany jest losowy sufiks)

**container_name** (domyślnie: telemetry): Bazowa nazwa kontenera blobowego (dodawany jest losowy sufiks)

_Do każdej nazwy dodawany jest losowy sufiks, aby uniknąć kolizji nazw w Azure._


## Wartości wyjściowe (outputs.tf):

**iot_hub_name**: Nazwa wygenerowanego IoT Hub

**iot_hub_connection_string**: Connection string SAS z dostępem do wysyłania danych

**storage_account_name**: Nazwa wygenerowanego Storage Account

**blob_container_name**: Nazwa kontenera blob, w którym zapisywane są dane

## Architektura logiczna:

Urządzenie (MQTT Client)

Azure IoT Hub

Routing (DeviceMessages)

Blob Storage Container (pliki JSON)

## Jak uruchomić infrastrukturę:

1. Wrzuć pliki terraform do Azure Shell przy pomocy opcji Zarządzaj plikami
2. Zainicjalizuj Terraform: terraform init
3. Wygeneruj plan zmian: terraform plan
4. Zastosuj konfigurację: terraform apply -auto-approve
5. W service IoT HUB dodaj ręcznie urządzenie wybierając klucz symetryczny
6. Skopiuj i użyj iot_hub_connection_string w kliencie (np. Python MQTT)

**Wysyłanie danych:**

Użyj SDK azure-iot-device w Pythonie oraz wygenerowanego connection stringa z outputów, aby wysyłać dane telemetryczne do IoT Hub.

**Odbieranie danych:**

Dane telemetryczne są zapisywane automatycznie w kontenerze blob jako pliki JSON, zgodnie z ustawionym wzorcem nazw plików.


