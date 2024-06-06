docker build -t metagroveclient .

docker run --name cl -e metagrove_BACKEND_URL=http://tester:80 -p 9000:9000 --network metagrove_default metagroveclient
