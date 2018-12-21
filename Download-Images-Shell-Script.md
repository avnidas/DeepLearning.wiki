Welcome to the DeepLearning wiki!


To Download Images: 

awk -F "\"*,\"*" '{print "curl",$4," > "$2}' image_urls_plant.csv > plant.sh
sh plant.sh
for f in *; do mv "$f" "$f.jpg"; done
