```
sudo docker stop miner
sudo mv /opt/helium/miner_data  /opt/helium/miner_data.bak
sudo mkdir -p /opt/helium/miner_data
cd /opt/helium/miner_data
curl https://helium-snapshots.nebra.com/latest.json
     *** note the height then replaced XXXXXXX in the following commands with it
sudo wget https://helium-snapshots.nebra.com/snap-XXXXXXX 
sudo docker start miner
     *** wait 10-15 minutes for miner to recreate the data folder
sudo docker exec miner miner repair sync_pause 
sudo docker exec miner miner repair sync_cancel
sudo docker exec miner miner snapshot load /var/data/snap-XXXXXXX & 
     *** wait 15 minutes or look at console log with
         tail -f /opt/helium/miner_data/log/console.log
sudo docker exec miner miner info height 
sudo docker restart miner
sudo rm -fr /opt/helium/miner_data.bak
```