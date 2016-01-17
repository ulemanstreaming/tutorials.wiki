<h3>If installation fails</h3>
<p>If for some reason installation was not successful, you will see a message to that effect; additional information may be available in the install log. The script cleans up after itself upon failure by removing any files and directories it may have already installed.</p>
<table style="height: 69px; border: 1px solid black; background-color: #e0e0e0;" width="100%">
<tbody>
<tr>
<td style="vertical-align: middle;" rowspan="1" width="70px"><a href="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/04/important.png"><img class="alignnone wp-image-6114 size-full" title="Info" src="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/04/important.png" alt="" width="132" height="132" /></a></td>
<td style="vertical-align: middle;">
<h3>Reasons why installation may fail 1</h3>
<p>The install script will not install over an existing <code>/home/streamsadmin/Workspaces</code> directory. This is to prevent overwriting any existing work. If you have existing work that you want to save, move or rename your Workspaces directory before running the install script. If there is nothing to save, simply delete the Workspaces directory and everything below it.</td>
</tr>
</tbody>
</table>
<table style="height: 69px; border: 1px solid black; background-color: #e0e0e0;" width="100%">
<tbody>
<tr>
<td style="vertical-align: middle;" rowspan="1" width="70px"><a href="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/04/important.png"><img class="alignnone wp-image-6114 size-full" title="Info" src="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/04/important.png" alt="" width="132" height="132" /></a></td>
<td style="vertical-align: middle;">
<h3>Reasons why installation may fail 2</h3>
<p>If you are not using the QSE VM and do not have <a href="http://ant.apache.org/bindownload.cgi">Apache Ant</a> (1.8 or later) or <a href="http://maven.apache.org/download.cgi#Installation">Apache Maven</a> (3.2 or later) installed in your environment, installation will fail. These two utilities are required to build the Internet Toolkit, which is used in the final chapter of the lab. Explaining exactly how to install these utilities is beyond the scope of this document. Other causes of failure may have to do with not being able to write files into subdirectories, such as permission problems, pre-existing files, and insufficient disk space.</td>
</tr>
</tbody>
</table>
<table style="height: 69px; border: 1px solid black; background-color: #e0e0e0;" width="100%">
<tbody>
<tr>
<td style="vertical-align: middle;" rowspan="1" width="70px"><a href="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/04/troubleshooting.png"><img class="alignnone wp-image-6115 size-full" title="Info" src="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/04/troubleshooting.png" alt="" width="132" height="132" /></a></td>
<td style="vertical-align: middle;">
<h3>Troubleshooting non-obvious failures</h3>
<p>If the progress messages and log file provide insufficient clues as to what went wrong, and you are an experienced Linux user (or have someone like that to help you) use a Terminal window to execute the install script from the command line. Before running it, execute this command:<br />
<code>export DEBUG=yes</code><br />
This greatly increases the information recorded in the log file and should allow you to pinpoint the problem.</td>
</tr>
</tbody>
</table>
