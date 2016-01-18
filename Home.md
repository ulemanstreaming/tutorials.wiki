<h2><strong>IBM Streams </strong><strong>Introductory Hands-On Lab</strong></h2>
<p>For use with the Streams <a href="https://www.ibm.com/services/forms/preLogin.do?source=swg-ibmistvi&S_TACT=M161075W">Quick Start Edition VMware Image</a> (QSE VM), Version 4.1.</p>
<h3>Getting started with IBM Streams</h3>
<p>This is an introductory-level lab and the best way to learn the basics of Streams application programming.</p>
<h3>Lab instructions</h3>
<p>The instructions for this lab are in PDF format. This allows you to download the instructions, print them if you like, and work on the lab offline.</p>
<p><a href="https://github.com/ulemanstreaming/tutorials/raw/4.1-update/introlab/Streams%204.1%20Lab%20Guide%201.0a%20qse.pdf" target="_blank"><span class="pn-btn">Download PDF (4 MB)</span></a></p>
<a name="downloadInstaller"></a><h3>Lab installation</h3>
<p>Beginning with version 4.0.1, the QSE VM does not come with the lab preinstalled, so you have to install it yourself. The rest of this page covers the details.</p>
<p><a href="https://github.com/ulemanstreaming/tutorials/raw/4.1-update/introlab/IntroLab_4.1.zip" target="_blank"><span class="pn-btn">Download Installation Package (4 MB)</span></a></p>
<p>These instructions guide you through the installation of all required components of the Introductory Lab for Streams 4.1. They assume you are using the <a href="https://www.ibm.com/services/forms/preLogin.do?source=swg-ibmistvi&S_TACT=M161075W">QSE VM</a>, but with minor adjustments for differences in environment they can can be used for any system with a Streams 4.1 installation.</p>
<p>The essence of this process is:</p>
<ol>
<li>Download the installation package <a href="https://github.com/ulemanstreaming/tutorials/raw/4.1-update/introlab/IntroLab_4.1.zip">IntroLab_4.1.zip</a>; see <a href="#downloadInstaller">link</a> above</li>
<li>Extract the contents of the installation zip file</li>
<li>Run the installation script (IntroLab_4.1_Install.sh)</li>
</ol>
<p>The script takes care of everything, automatically. It does not matter which directory contains the script, nor what your present working directory is when you run it.</p>
<table style="height: 69px; border: 1px solid black; background-color: #e0e0e0;" width="100%">
<tbody>
<tr>
<td style="vertical-align: middle;" rowspan="1" width="70px"><a href="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/04/information.png"><img class="alignnone wp-image-6113 size-full" title="Info" src="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/04/information.png" alt="" width="132" height="132" /></a></td>
<td style="vertical-align: middle;">
<h3>For advanced Linux users</h3>
<p>The detailed instructions below are intended for users who are unfamiliar with Linux and command shells; they avoid the command line altogether. If you are proficient in Linux and the <code>bash</code> shell, you should have no problem mapping these to an equivalent command sequence, if you prefer.</td>
</tr>
</tbody>
</table>
<ol>
<li>If you got to this page from another environment, open it from within the Streams Quick Start Edition VMware image.  (Naturally, this assumes that you have internet access from within VMware.)</li>
<li><strong>Click</strong> the <strong>Download Installation Package (4 MB)</strong> <a href="#downloadInstaller">link</a> at the top of this section. By default, Firefox will open the package with the Archive Manager; to let it go ahead, click<strong> OK</strong> in the <strong>Opening IntroLab_4.1.zip</strong> dialog.</li>
<li>In the <strong>Archive Manager</strong>, click<strong> Extract </strong><img class=" wp-image-7644 alignnone" src="https://developer.ibm.com/streamsdev/wp-content/uploads/sites/15/2015/07/extract.png" alt="extract" width="122" height="40" /> in the tool bar.
<ul>
<li>In the <strong>Extract</strong> dialog, accept all defaults and click<strong> Extract</strong> to put the files in the <code>streamsadmin</code> home folder.</li>
<li>In the <strong>Extracting files from archive</strong> dialog, click <strong>Show the Files </strong>to open a File Browser showing the extracted files in that folder.</li>
<li>Close the Archive Manager.</li>
</ul>
</li>
<li>Double-click on the <strong>IntroLab_4.0.1_Install.sh</strong> shell script; in the dialog, click <strong>Run in terminal</strong>.</li>
<li>A <strong>Terminal</strong> window opens up, displaying progress. More detailed progress messages are written to the <code>IntroLab_4.1_Install.log</code> file (in the same folder). Installation will take up to five minutes or so, in part depending on the speed of your internet connection; it includes building a required toolkit, which involves downloading additional components, and building all the lab projects. When the installation is complete, <strong>press any key</strong> to terminate the script and close the Terminal.</li>
</ol>
<p>The script removes itself as well as the installation files archive, so after successful completion you only have the downloaded zip file, the installation log, and an uninstall script in your home folder (in addition to any files already there before you started).</p>
<p>The <strong>uninstall script</strong>, <code>IntroLab_4.1_Uninstall.sh</code>, removes all files related to this lab, including toolkits, data, and workspaces. It issues extra prompts to guard against unintentional deletion of any work you may have added to the workspaces. You may keep this script around in case you want to clean up your environment someday.</p>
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