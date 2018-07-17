ng v4.4.7, angular-cli v1.7.4
* To build the dist folder : `ng build --prod -e=loop --aot --sm -bh=/media/analytics/dist/loop/ -op=dist/loop`
* To keep dist folder when restarting development server : `ng serve --delete-output-path=false`

ng v6+, angular-cli v6+ ( requires node v8.9+)
* To build the dist folder : `ng build --prod -c=loop --aot --base-href=/media/analytics/dist/loop/ --output-path=dist/loop`
* To keep dist folder when restarting development server : `ng serve --delete-output-path=false`
