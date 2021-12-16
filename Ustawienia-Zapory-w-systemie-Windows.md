# Tworzenie nowych reguł zapory
W programie PowerShell (uruchomionym jako administrator) wpisz:

```
# Inbound rules
New-NetFirewallRule -Name mcServerInTCP -DisplayName 'Minecraft Server Inbound Rule for TCP protocol' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 25565 -Group 'mcServer'
New-NetFirewallRule -Name mcServerInUDP -DisplayName 'Minecraft Server Inbound Rule for UDP protocol' -Enabled True -Direction Inbound -Protocol UDP -Action Allow -LocalPort 25565 -Group 'mcServer'

# Outbound rules
New-NetFirewallRule -Name mcServerOutTCP -DisplayName 'Minecraft Server Outbound Rule for TCP protocol' -Enabled True -Direction Outbound -Protocol TCP -Action Allow -LocalPort 25565 -Group 'mcServer'
New-NetFirewallRule -Name mcServerOutUDP -DisplayName 'Minecraft Server Outbound Rule for UDP protocol' -Enabled True -Direction Outbound -Protocol UDP -Action Allow -LocalPort 25565 -Group 'mcServer'
```

Oczywiście musisz zmienić port jeśli korzystasz z innego niż `25565`.

# Wyłączanie reguł zapory
Żeby, wyłączyć pojedyncze reguły wpisz:

```
Disable-NetFirewallRule -Name mcServerInTCP
Disable-NetFirewallRule -Name mcServerInUDP
Disable-NetFirewallRule -Name mcServerOutTCP
Disable-NetFirewallRule -Name mcServerOutUDP
```

lub, żeby wyłączyć wszystkie:

```
Disable-NetFirewallRule -Group 'mcServer'
```
# Włączanie reguł zapory

Żeby, ponownie włączyć wszystkie reguły wpisz:
```
Enable-NetFirewallRule -Group 'mcServer'
```