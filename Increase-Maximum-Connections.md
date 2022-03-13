# Theory (Experimental and Unconfirmed)
Increase the max inbound and gossip connections should decrease dropped/failed witnesses. May increase bandwidth usage

> Changes will be removed upon upgrading of the helium docker image!

1. `docker exec -it miner sh`
1. `vi config/sys.config`
1. `/max_inbound`
1. Change `{max_inbound_connections, 6},` to `{max_inbound_connections, 20},`
1. Change `{outbound_gossip_connections, 2},` to `{outbound_gossip_connections, 10},`
    1. Note: feel free to experiment with the values. 100/50, 200/100 has also worked. 
1. `exit`
1. `docker stop miner && docker start miner`

Keep track of your peer book (`sudo docker exec miner miner peer book -c`) try to keep the number less than _200,000_


[Source](https://github.com/helium/miner/issues/1306#issuecomment-1036531223)