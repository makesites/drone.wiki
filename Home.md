<h3>Introduction</h3>

<p>Based on the Amazon Linux x64, this server is bundled with Node.js , Nginx and PHP5 - setup and ready to use.</p>

<p>Designed with minimal footprint and modular architecture in mind, localhost is driven by the node app <a href="https://github.com/makesites/drone">Drone</a> that provides a simplified yet agile setup that:</p>
<ul>
  <li>Uses the <a href="http://nodejs.org/docs/latest/api/cluster.html">cluster</a> library from the Node.js API to reach maximum performance in a multi-core environment.</li>
  <li>Can redirect by proxy to other node apps, websites run with nginx or other web destination on other servers.</li>
</ul>

<p>Drone is hosted on <a href="https://github.com/">Github</a> as an open source project, where you can follow its development:</p>
<p><b>Repo:</b> <a href="https://github.com/makesites/drone">https://github.com/makesites/drone</a></p>

<p>&nbsp;</p>


<h3>Pre-installed Software</h3>
<ul>
  <li><b>git</b> v1.7.4.5</li>
  <li><b>node</b> v0.8.2 (stable)</li>
  <li><b>nginx</b> v1.0.15</li>
  <li><b>php</b> v5.3.13</li>
</ul>

<p>&nbsp;</p>

<h3>Global node modules</h3>
<ul>
  <li><b>npm</b> v1.1.37</li>
  <li><b>express</b> v2.5.11</li>
  <li><b>mongoose</b> v2.7.1</li>
  <li><b>http-proxy</b> v0.8.1</li>
</ul>

<p>&nbsp;</p>


<h3>Usage</h3>

<p>Upon start up initialise the nginx server and start the drone deamon (that creates the cluster and proxy): </p>

<pre>

    sudo /etc/init.d/nginx start
    sudo start drone
    sudo monit -d 60-c /etc/monit/drone

</pre>

<p>Drone is checked out straight from the repo at <b>/local/drone/</b> and it's advisable to pull the latest version straight away. You'll also need to configure the routes based on your websites, available in the <b>./config/routes.js</b> sub-folder.</p>

<p>The nginx server is running on <b>port 3000</b> and you'll need to setup the virtual hosts and configure the websites running on that server to listen to the same port.</p>

<p>Root website folder, that is expected to host all the websites is: <b>/var/www/</b></p>

<p>More information / help can be found at the drone wiki: </p>
<p><b>Wiki:</b> <a href="https://github.com/makesites/drone/wiki">https://github.com/makesites/drone/wiki</a></p>

<p>&nbsp;</p>


<h3>Credits</h3>

<p>Created by Makis Tracend (<a href="http://github.com/tracend">@tracend</a>) for K&D Interactive (<a href="http://kdi.co/">www.kdi.co</a>) </p>

<p>Distributed freely under the Creative Commons license (<a href="http://creativecommons.org/licenses/by/3.0/">Attribution 3.0 Unported</a>). </p>

<p>Drone node app maintained by <a href="http://makesites.org/">MakeSites.org</a></p>



