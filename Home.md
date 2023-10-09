Welcome to the Ip-assignment-8 wiki!

[Analyzing_Decentralized_Protocol](https://github.com//Analyzing_Decentralized_Protocol/wiki#analyzing_decentralized_protocol)

[1.Download the BitTorrent software from the given link ](https://github.com//Analyzing_Decentralized_Protocol/wiki#1download-the-bittorrent-software-from-the-given-link-httpswwwbittorrentcom)https://www.bittorrent.com/.

![Screenshot 2023-10-09 211418](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/7d09d354-4eae-48af-9342-bc5fd462ffea)


[2.Then download any one Torrent file and then save it on your device.](https://github.com//Analyzing_Decentralized_Protocol/wiki#2then-download-any-one-torrent-file-and-then-save-it-onyour-device)

![Screenshot 2023-10-09 213346](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/7675914f-7041-4fd6-9afb-e31c4fa01800)


[3.Open Wireshark in the background by choosing the appropriate interface.](https://github.com//Analyzing_Decentralized_Protocol/wiki#3open-wireshark-in-the-background-by-choosing-the-appropriate-interface)

![Screenshot 2023-10-09 223029](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/a075a65e-597c-4607-ae70-0b48b157ee3d)


[4.Then open your torrent file and start the download at least 20%. Stop the capture and document the answers to the**** following questions:](https://github.com//Analyzing_Decentralized_Protocol/wiki#4then-open-your-torrent-file-and-start-the-download-at-least-20-stop-the-capture-and-document-the-answers-to-the-following-questions)
Give a detailed study about the working of BitTorrent in your downloading scenario.

Loading a torrent file into the BitTorrent client, a computer joins a BitTorrent network.
A tracker specified in the torrent file is contacted by the BitTorrent network, which contains a special server keeping track of all connected computers.
The bits of files in the torrent are then downloaded by the BitTorrent client.
That data is then uploaded to other BitTorrents by the BitTorrent clients.
This process creates a huge swarm of BitTorrents, all downloading and uploading the same torrent.
Protocol Level Analysis

The BitTorrent peer-to-peer protocol is a communication method used by BitTorrent clients to efficiently distribute and share files among a large number of peers. It operates on a decentralized network, where each participating peer can simultaneously act as both a downloader and an uploader.

Tracker’s status.

![2](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/d8daf0b1-edda-4048-948a-4d04b2e0f045)


The purpose of the tracker status and trackers column in BitTorrent is to provide real-time information about the availability and connectivity of peers in the network, allowing users to track and manage the progress of their downloads and uploads.

DHT status

![Screenshot 2023-10-09 222711](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/e23dbd3d-bfbd-410c-8199-146ac00bf67c)


The DHT (Distributed Hash Table) status in BitTorrent refers to the functionality that allows peers to connect and discover other peers directly without relying on a central tracker, enhancing decentralization and improving the overall efficiency of the peer-to-peer network.

Identify other peers involved in the communication

![Screenshot 2023-10-09 224559](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/a02d94a1-d7ef-4bb8-9c1e-aab53cb013ac)


Other Peers can be found from the Peers Column

identify the name of the file downloaded.

![Screenshot 2023-10-09 220837](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/8d99c3cd-85d8-411b-9c9f-6b745a3df4c1)


In the filter, responses and see the data of the website.

We can also see metadata of the file being transferred in the form of hash in the UDP filter

![Screenshot 2023-10-09 221019](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/217d26de-827d-4ec1-b186-63cc5b96ed43)


[Try to export the 20% of data you have captured as traffic in Wireshark while downloading filesin Torrent.](https://github.com/6701/Analyzing_Decentralized_Protocol/wiki#try-to-export-the-20-of-data-you-have-captured-as-traffic-in-wireshark-while-downloading-filesin-torrent)

![Screenshot 2023-10-09 221119](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/8486db36-4bf6-42a7-b2ee-347e2b312ae0)

[Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. (https://github.com/6701/Analyzing_Decentralized_Protocol/wiki#after-the-download-completes-and-when-it-starts-seeding-open-the-wireshark-and-analyze-the-information-being-transferred-in-that-traffic-document-the-difference-in-network-traffic)
Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent

![Screenshot 2023-10-09 221255](https://github.com/kishore0804/Ip-assignment-8/assets/109405629/084a815f-a538-42af-bb6f-42fc196adb3a)

