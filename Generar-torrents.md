
Instala [maxogden/torrent](https://github.com/maxogden/torrent).

```bash
% npm install -g torrent
```

Genera el torrent

```bash
% mkdir directorio-para-la-base-de-datos
% cd directorio-para-la-base-de-datos
% wget una-base-de-datos.csv
% cd ..
% torrent create directorio-para-la-base-de-datos/ -o una-base-de-datos.torrent --tracker http://algun-tracker/announce
```

Demo real

```bash
% torrent create red-nacional-de-caminos/ -o red-nacional-de-caminos.torrent --tracker udp://tracker.coppersurfer.tk:6969 --tracker udp://tracker.opentrackr.org:1337
% torrent seed red-nacional-de-caminos.torrent
Verified files successfully!
Seeding red-nacional-de-caminos.torrent
Connected to 0/0 peers
Uploaded 0 B (0 B)
...
Connected to 0/1 peers
Uploaded 157.09 MB (439.09 kB)
```
