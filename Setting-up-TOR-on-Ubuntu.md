	lsb_release -a

	echo "deb http://deb.torproject.org/torproject.org trusty main" | sudo tee -a /etc/apt/sources.list
	echo "deb http://deb-src http://deb.torproject.org/torproject.org trusty main" | sudo tee -a /etc/apt/sources.list
	echo "deb http://deb.torproject.org/torproject.org tor-experimental-0.2.7.x-trusty main" | sudo tee -a /etc/apt/sources.list
	echo "deb-src http://deb.torproject.org/torproject.org tor-experimental-0.2.7.x-trusty main" | sudo tee -a /etc/apt/sources.list
	apt-get update
	apt-get install tor deb.torproject.org-keyring
	sudo /etc/init.d/tor start

	apt-get install polipo

	** Edit /etc/polipo/config and add the following 
	nano /etc/polipo/config
	socksParentProxy = localhost:9050
	diskCacheRoot=""
	disableLocalInterface=""

	sudo /etc/init.d/polipo restart

	curl --proxy http://localhost:8123 https://check.torproject.org/ | grep "Congrat"

