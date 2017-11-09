# Mccree Dev document

## Get Start

- clone the project
- Install [Lerna](https://github.com/lerna/lerna) global.
```
npm install --global lerna
```
- run the init shell
```
./scripts/init.sh
```
- Bootstrap lerna
```
lerna bootstrap
```

### Nginx config 

```
server {
        listen       80;
        server_name  mccree.panda.tv;

        charset utf8;

        #access_log  logs/host.access.log  main;
        add_header 'Access-Control-Expose-Headers' 'Location';

        root D:\Projects\mccree\packages\panda-mccree-live;

        location / {
            index index.html;
        }
}
```

Then visit mccree.panda.tv/demo
