<html>
<body>
<!--StartFragment--><h2 id="ArchiveLogCopyUtility-Introduction" style="margin: 0px; padding: 0px; font-weight: normal; text-transform: none; font-size: 30px !important; line-height: 1.5; letter-spacing: -0.008em; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Introduction</strong></h2><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The archive log copy utility will allow you to copy archive logs from a source (either ASM diskgroup or file system) to a remote destination disk group or file system. This script is to be used for times when temporary copies of archive logs are needed to be copied to a remote location for a relatively short period of time (days to weeks).</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">These times might include:</p><ul style="margin: 10px 0px 0px; list-style-type: disc; color: rgb(23, 43, 77); font-family: Arial; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li>Building a standby database</li><li>Re-building a standby, 724 or DR database</li><li>SVC refreshes</li><li>Large full refreshes</li><li>Flip projects - on initial build of standby DB - use in place of ALR</li></ul><h2 id="ArchiveLogCopyUtility-NewFeatures(re-factor/re-writeofASMcopyutility)" style="margin: 30px 0px 0px; padding: 0px; font-weight: normal; text-transform: none; font-size: 30px !important; line-height: 1.5; letter-spacing: -0.008em; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>New Features</strong><span> </span>(re-factor/re-write of ASM copy utility)</h2><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This utility is a re-factor/re-write of the<a href="https://wiki.com/display/CDST/ASM+archivelog+copy+utility" class="external-link" rel="nofollow" style="color: rgb(0, 82, 204); text-decoration: underline;"><span> </span>ASM copy utility</a>.  As more usage of the script/utility has occurred - additional features and/or use cases have come up that needed to be addressed.  It was no longer appropriate to call this the ASM copy utility - as the script has the capability to handle multiple use-cases/combinations of ASM =&gt; filesystem, ASM =&gt; ASM, filesystem =&gt; ASM, and filesystem =&gt; filesystem.</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">One major change in the copy utility is that the script gets deployed to the target environment/host.  The old script used to get deployed to the source environment/host.  This means that we are now doing a "pull" of archive logs instead of a "push".  This works better for flips.</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">In addition the following are new features:</p><ul style="margin: 10px 0px 0px; list-style-type: disc; color: rgb(23, 43, 77); font-family: Arial; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li>Supports AIX</li><li>Can handle all use-cases/combinations of ASM/file system copies</li><li>Parallel log copies - can instantiate multiple "threads" or instances of itself using launcher script</li><li>Better/smoother parameter input collection and handling</li><li>Can handle 11.1.0.7 Oracle database/ASM and above</li></ul><div class="confluence-information-macro confluence-information-macro-information conf-macro output-block" data-hasbody="true" data-macro-name="info" style="margin: 10px 0px 1em; padding: 10px 10px 10px 36px; background: rgb(252, 252, 252); border: 1px solid rgb(170, 184, 198); border-radius: 5px; color: rgb(51, 51, 51); min-height: 20px; position: relative; font-family: Arial; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="title" style="margin: 0px; padding: 0px; font-size: 14px; font-weight: bold;">Please Note</p><span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon" style="--aui-icon-size: 16px; --aui-icon-font: &quot;Adgs Icons&quot;; background-repeat: no-repeat; background-position: 0px 0px; border: none; display: block; font-size: 0px; height: var(--aui-icon-size); line-height: 20px; margin: 0px; padding: 0px; position: absolute; text-align: left; vertical-align: text-bottom; width: var(--aui-icon-size); --aui-ig: &quot;\f16f&quot;; text-decoration: none; left: 10px; top: 12px; color: rgb(74, 103, 133);"></span><div class="confluence-information-macro-body" style="margin: 0px; padding: 0px;"><p style="margin: 0px; padding: 0px; font-size: 14px;">The file system to ASM copy use case has not been tested yet. All other use cases have been successfully tested/used. The FS =&gt; ASM use case has limited availability in cpx/RHO. It may be applicable for a flip. If you are needed to use this use case - it is implemented in the script but not tested. Please contact Gary Coy before using that use case (gary.coy@cp.com).</p></div></div><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="color: rgb(51, 51, 51); font-size: 20px;"><br></strong></p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="color: rgb(51, 51, 51); font-size: 20px;">Requirements</strong></p><ul style="margin: 10px 0px 0px; list-style-type: disc; color: rgb(23, 43, 77); font-family: Arial; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li>Runs on RHEL 6.x/OEL 6.x and above, AIX 6.x and above</li><li>11.1.0.7 Oracle database/ASM and above</li><li>ssh key equivalence will need to be established between source and target</li><li>tnsnames.ora entry required on target host for source database connection</li></ul><h2 id="ArchiveLogCopyUtility-Considerations" style="margin: 30px 0px 0px; padding: 0px; font-weight: normal; text-transform: none; font-size: 30px !important; line-height: 1.5; letter-spacing: -0.008em; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Considerations</strong></h2><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This script is meant to copy archive logs from a source to a remote destination.  It is up to you to consider storage retention/time requirements on the remote destination.  For example - perhaps you are copying logs to seed a standby database.  But you don't want to enable a permanent log shipping destination.  You should probably consider having an automated script to catalog the copied logs, apply them in MRP, and run a purge script to delete them.</p><div class="confluence-information-macro confluence-information-macro-information conf-macro output-block" data-hasbody="true" data-macro-name="info" style="margin: 10px 0px 1em; padding: 10px 10px 10px 36px; background: rgb(252, 252, 252); border: 1px solid rgb(170, 184, 198); border-radius: 5px; color: rgb(51, 51, 51); min-height: 20px; position: relative; font-family: Arial; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="title" style="margin: 0px; padding: 0px; font-size: 14px; font-weight: bold;">Note</p><span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon" style="--aui-icon-size: 16px; --aui-icon-font: &quot;Adgs Icons&quot;; background-repeat: no-repeat; background-position: 0px 0px; border: none; display: block; font-size: 0px; height: var(--aui-icon-size); line-height: 20px; margin: 0px; padding: 0px; position: absolute; text-align: left; vertical-align: text-bottom; width: var(--aui-icon-size); --aui-ig: &quot;\f16f&quot;; text-decoration: none; left: 10px; top: 12px; color: rgb(74, 103, 133);"></span><div class="confluence-information-macro-body" style="margin: 0px; padding: 0px;"><p style="margin: 0px; padding: 0px; font-size: 14px;"><span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon" style="--aui-icon-size: 16px; --aui-icon-font: &quot;Adgs Icons&quot;; background-repeat: no-repeat; background-position: 0px 0px; border: none; display: block; font-size: 0px; height: var(--aui-icon-size); line-height: 20px; margin: 0px; padding: 0px; position: absolute; text-align: left; vertical-align: text-bottom; width: var(--aui-icon-size); --aui-ig: &quot;\f16f&quot;; text-decoration: none; left: 10px; top: 12px; color: rgb(255, 255, 255);"> </span></p><div class="confluence-information-macro-body" style="margin: 0px; padding: 0px;"><p style="margin: 0px; padding: 0px; font-size: 14px;">Archive logs that are copied to the remote &lt;DEST_DG_NAME&gt;/temparch are NOT cataloged in RMAN.</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px;">You will need to catalog them in RMAN before starting MRP or media recovery.</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px;">Example:</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px;">m6041 # set environment for m6041 instance</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px;">rman target /</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px;">rman&gt; catalog start with '+M604_DG_FLASH/temparch' . # Note: this will catalog all files in the +M604_DG_FLASH/temparch directory.</p></div></div></div><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span style="color: rgb(51, 51, 153);"><strong>If you need to retain logs for a reasonably long period of time - you'd better be aware of average daily archive log generation size from your source database</strong></span>.  The below query can be run against the source database to obtain this information:</p><div class="confluence-information-macro confluence-information-macro-information conf-macro output-block" data-hasbody="true" data-macro-name="info" style="margin: 10px 0px 1em; padding: 10px 10px 10px 36px; background: rgb(252, 252, 252); border: 1px solid rgb(170, 184, 198); border-radius: 5px; color: rgb(51, 51, 51); min-height: 20px; position: relative; font-family: Arial; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p class="title" style="margin: 0px; padding: 0px; font-size: 14px; font-weight: bold;">Note</p><span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon" style="--aui-icon-size: 16px; --aui-icon-font: &quot;Adgs Icons&quot;; background-repeat: no-repeat; background-position: 0px 0px; border: none; display: block; font-size: 0px; height: var(--aui-icon-size); line-height: 20px; margin: 0px; padding: 0px; position: absolute; text-align: left; vertical-align: text-bottom; width: var(--aui-icon-size); --aui-ig: &quot;\f16f&quot;; text-decoration: none; left: 10px; top: 12px; color: rgb(74, 103, 133);"></span><div class="confluence-information-macro-body" style="margin: 0px; padding: 0px;"><p class="title" style="margin: 0px; padding: 0px; font-size: 14px;">Average Daily Log Generation</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px;"><span class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon" style="--aui-icon-size: 16px; --aui-icon-font: &quot;Adgs Icons&quot;; background-repeat: no-repeat; background-position: 0px 0px; border: none; display: block; font-size: 0px; height: var(--aui-icon-size); line-height: 20px; margin: 0px; padding: 0px; position: absolute; text-align: left; vertical-align: text-bottom; width: var(--aui-icon-size); --aui-ig: &quot;\f16f&quot;; text-decoration: none; left: 10px; top: 12px; color: rgb(255, 255, 255);"> </span></p><div class="confluence-information-macro-body" style="margin: 0px; padding: 0px;"><pre data-bidi-marker="true" style="margin: 0px; padding: 0px; font-family: ConfluenceInstalledFont, monospace;">Run against source database:</pre><pre data-bidi-marker="true" style="margin: 10px 0px 0px; padding: 0px; font-family: ConfluenceInstalledFont, monospace;">with daily_summary as<br>(<br>select trunc(COMPLETION_TIME,'DD') Day, thread#,<br>    round(sum(BLOCKS*BLOCK_SIZE)/1048576) MB,count(*) Archives_Generated<br>from v$archived_log</pre><pre data-bidi-marker="true" style="margin: 10px 0px 0px; padding: 0px; font-family: ConfluenceInstalledFont, monospace;">where dest_id=1</pre><pre data-bidi-marker="true" style="margin: 10px 0px 0px; padding: 0px; font-family: ConfluenceInstalledFont, monospace;">group by trunc(COMPLETION_TIME,'DD'),thread#<br>)<br>select round(sum(mb)/(max(day) - min(day))) AVG_DAILY_MB from daily_summary;</pre></div></div></div><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Ensure you have enough space to retain the logs you need to retain in your remote/destination disk group.  The script will not assist with that.  Ensure you have a scheme (monitoring/alerting) in place on the remote side to ensure that diskgroups don't fill up and cause issues.</p><h1 id="ArchiveLogCopyUtility-Deployment" style="margin: 30px 0px 0px; padding: 0px; font-size: 2.5em; line-height: 1.25; letter-spacing: -0.01em; font-weight: normal; text-transform: none; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Deployment</h1><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Log in to the<span> </span><span style="color: rgb(255, 0, 0);"><strong>target</strong><span> </span></span>database node as <span style="color: rgb(255, 102, 0);">oracle</span>.</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Issue the following commands:</p><div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="margin: 10px 0px; padding: 0px; color: rgb(51, 51, 51); border: 1px solid rgb(223, 225, 229); overflow: auto; border-radius: 3px; background-color: rgb(255, 255, 255); font-family: Arial; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="codeContent panelContent pdl" style="margin: 0px; padding: 0px; background: rgb(255, 255, 255); color: rgb(51, 51, 51); text-align: left; font-size: 14px; line-height: 20px; overflow: hidden; border-bottom-left-radius: 3px; border-bottom-right-radius: 3px;"><div style="margin: 0px; padding: 0px;"><div id="highlighter_322585" class="syntaxhighlighter sh-confluence nogutter  java" style="margin: 0px; padding: 0px; width: 1042.33px; position: relative; overflow: auto; font-size: 1em; background-color: rgb(255, 255, 255) !important;">

cd /home/oracle
wget --header "Authorization: token ${DBSVC_GITHUB}" https://raw.github.cp.com/cpxdbservices/deploy_stuff/master/deploy_alcopy_master.ksh
chmod 750 deploy_alcopy_master.ksh
./deploy_alcopy_master.ksh  

Note:  If you are working a flip or working on an OMS site or something that cannot communicate with github.cp.com - you will need to use "Manual Deployment" below.  

Note:  Using the deployment script above will remove/wipe-out the /home/oracle/alcopydirectory (if it exists). If you need/wish to save off anything from a previous run of archivelog_copy please do so manually.  

run the config_params.sh script to gather necessary parameters:  in /home/oracle/alcopy:./config_params.ksh  

Follow the prompts and input all information.  
The script will produce a file called copy_params.txt in /home/oracle/alcopy.  The script prompts you for the config file name.  Use copy_params.txt.  Only use a different name to store a different config. or a test config. The script expects a name of 'copy_params.txt'.  The copy_params.txt file will be used to start the copy process 

(see 'Execution' below):  Monitor the /home/oracle/alcopy/archivelog_copy_*.log file(s) for progress. It will also alert you to log copy failures or issues. 
 
-----------------------------------------------------------------------
Manual Deployment:  

Find an intermediate location that you can access both github.cp.com from -and your target host (host you wish to deploy to).Your laptop should work well.  Get the v1.0.zip file of the alcopy repository to your intermediate location:  
wget --header "Authorization: token ${DBSVC_GITHUB}" https://github.cp.com/cpxdbservices/alcopy/archive/v1.0.zip  

``_scp, ftp or copy the v1.0.zip file to /home/oracle on your target host [ as oracle ]  Then perform the following [as oracle]:  _``
``_cd /home/oracle  _``
``_Look for /home/oracle/alcopy directory.  _``
``_If it exists either remove it or move it out of the way.  _``
``_unzip v1.0.zip_``
``_mv alcopy-1.0 alcopy_``
``_cd /home/oracle/alcopychmod 750 *.ksh  _``
``_cd /home/oraclerm -f v1.0.zip  _``
``_Resume instructions from above from running "./config_params.ksh"_``
``--``


</div></div></div></div><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><br></p><h2 id="ArchiveLogCopyUtility-RetryingFailures" style="margin: 30px 0px 0px; padding: 0px; font-weight: normal; text-transform: none; font-size: 30px !important; line-height: 1.5; letter-spacing: -0.008em; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Retrying Failures</strong></h2><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">First stop the script from running the method outlined in "Stopping Execution (gracefully)" above.</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Fix the reason for the failures (for example: ran out of space on remote DG, network issue, sys password changed, etc.)</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Carefully edit the copy_logseqs_th&lt;thread#&gt;.txt (for each thread) - and change all the F: status codes to C:.   Do not remove lines or change anything but the F: to C:.</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Start up the script (in nohup) again.  It will re-process the (formerly) F: files.</p><h2 id="ArchiveLogCopyUtility-Stopping/Resuming" style="margin: 30px 0px 0px; padding: 0px; font-weight: normal; text-transform: none; font-size: 30px !important; line-height: 1.5; letter-spacing: -0.008em; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Stopping/Resuming</strong></h2><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">It is possible to stop the copy script and have it pick up where it left off.  </p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The processing of archivelog_copy.ksh is predicated on the idea that the copy_logseqs_th&lt;thread#&gt;.txt are left intact.  It is possible to pause/resume the script just by stopping and re-starting it.  The log files/sequences are stored in ascending order in copy_logseqs_th&lt;thread#&gt;.txt.  It is possible to edit the file (for retrying failures for example) to manipulate how the copy program behaves.  If you choose to do so - gracefully stop the copy first, carefully edit, then re-start.</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">If log sequences/names are manually added to copy_logseqs_th&lt;thread#&gt;.txt - be careful.  If the sequences are out of order, the copy script could behave strangely (re-sending files, skipping, etc.).</p><p style="margin: 10px 0px 0px; padding: 0px; font-size: 14px; color: rgb(23, 43, 77); font-family: Arial; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">After the copy is completed - you may wish to retain the copy_logseqs_th&lt;thread#&gt;.txt files for a while.  If it is necessary to resume copying for some reason - these files will be necessary to resume.</p><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>Introduction
The archive log copy utility will allow you to copy archive logs from a source (either ASM diskgroup or file system) to a remote destination disk group or file system. This script is to be used for times when temporary copies of archive logs are needed to be copied to a remote location for a relatively short period of time (days to weeks).

These times might include:

Building a standby database
Re-building a standby, 724 or DR database
SVC refreshes
Large full refreshes
Flip projects - on initial build of standby DB - use in place of ALR
New Features (re-factor/re-write of ASM copy utility)
This utility is a re-factor/re-write of the[ ASM copy utility](https://wiki.ucern.com/display/CDST/ASM+archivelog+copy+utility).  As more usage of the script/utility has occurred - additional features and/or use cases have come up that needed to be addressed.  It was no longer appropriate to call this the ASM copy utility - as the script has the capability to handle multiple use-cases/combinations of ASM => filesystem, ASM => ASM, filesystem => ASM, and filesystem => filesystem.

One major change in the copy utility is that the script gets deployed to the target environment/host.  The old script used to get deployed to the source environment/host.  This means that we are now doing a "pull" of archive logs instead of a "push".  This works better for flips.

In addition the following are new features:

Supports AIX
Can handle all use-cases/combinations of ASM/file system copies
Parallel log copies - can instantiate multiple "threads" or instances of itself using launcher script
Better/smoother parameter input collection and handling
Can handle 11.1.0.7 Oracle database/ASM and above
Please Note

The file system to ASM copy use case has not been tested yet. All other use cases have been successfully tested/used. The FS => ASM use case has limited availability in cpx/RHO. It may be applicable for a flip. If you are needed to use this use case - it is implemented in the script but not tested. Please contact Gary Coy before using that use case (gary.coy@cp.com).



Requirements

Runs on RHEL 6.x/OEL 6.x and above, AIX 6.x and above
11.1.0.7 Oracle database/ASM and above
ssh key equivalence will need to be established between source and target
tnsnames.ora entry required on target host for source database connection
Considerations
This script is meant to copy archive logs from a source to a remote destination.  It is up to you to consider storage retention/time requirements on the remote destination.  For example - perhaps you are copying logs to seed a standby database.  But you don't want to enable a permanent log shipping destination.  You should probably consider having an automated script to catalog the copied logs, apply them in MRP, and run a purge script to delete them.

Note

 

Archive logs that are copied to the remote <DEST_DG_NAME>/temparch are NOT cataloged in RMAN.

You will need to catalog them in RMAN before starting MRP or media recovery.

Example:

m6041 # set environment for m6041 instance

rman target /

rman> catalog start with '+M604_DG_FLASH/temparch' . # Note: this will catalog all files in the +M604_DG_FLASH/temparch directory.

If you need to retain logs for a reasonably long period of time - you'd better be aware of average daily archive log generation size from your source database.  The below query can be run against the source database to obtain this information:

Note

Average Daily Log Generation

 

Run against source database:
with daily_summary as
(
select trunc(COMPLETION_TIME,'DD') Day, thread#,
    round(sum(BLOCKS*BLOCK_SIZE)/1048576) MB,count(*) Archives_Generated
from v$archived_log
where dest_id=1
group by trunc(COMPLETION_TIME,'DD'),thread#
)
select round(sum(mb)/(max(day) - min(day))) AVG_DAILY_MB from daily_summary;
Ensure you have enough space to retain the logs you need to retain in your remote/destination disk group.  The script will not assist with that.  Ensure you have a scheme (monitoring/alerting) in place on the remote side to ensure that diskgroups don't fill up and cause issues.

Deployment
Log in to the target database node as oracle.

Issue the following commands:

cd /home/oracle
wget --header "Authorization: token ${DBSVC_GITHUB}" https://raw.github.cp.com/cpxdbservices/deploy_stuff/master/deploy_alcopy_master.ksh
chmod 750 deploy_alcopy_master.ksh
./deploy_alcopy_master.ksh
  
Note:  If you are working a flip or working on an OMS site or something that cannot
communicate with github.cp.com - you will need to use "Manual Deployment" below.
  
Note:  Using the deployment script above will remove/wipe-out the /home/oracle/alcopy
directory (if it exists). If you need/wish to save off anything from a previous run of
archivelog_copy please do so manually.
  
run the config_params.sh script to gather necessary parameters:
  
in /home/oracle/alcopy:
./config_params.ksh
  
Follow the prompts and input all information.  The script will produce a file called
copy_params.txt in /home/oracle/alcopy. 
 
The script prompts you for the config file name.  Use copy_params.txt.  Only use a
different name to store a different config. or a test config. 
The script expects a name of 'copy_params.txt'.
  
The copy_params.txt file will be used to start the copy process (see 'Execution' below):
  
Monitor the /home/oracle/alcopy/archivelog_copy_*.log file(s) for progress.

It will also alert you to log copy failures or issues.
  
-----------------------------------------------------------------------

Manual Deployment:
  
Find an intermediate location that you can access both github.cp.com from and your target host (host you wish to deploy to).
  
Get the v1.0.zip file of the alcopy repository to your intermediate location:
  
wget --header "Authorization: token ${DBSVC_GITHUB}" https://github.cp.com/cpxdbservices/alcopy/archive/v1.0.zip
  
scp, ftp or copy the v1.0.zip file to /home/oracle on your target host [ as oracle ]
  
Then perform the following [as oracle]:
  
cd /home/oracle
  
Look for /home/oracle/alcopy directory.  If it exists either remove it or move it out of the way.
  
unzip v1.0.zip
mv alcopy-1.0 alcopy
cd /home/oracle/alcopy
chmod 750 *.ksh
  
cd /home/oracle
rm -f v1.0.zip
  
Resume instructions from above from running "./config_params.ksh"


Note:

Once you have stored your parameters in copy_params.txt - it is possible to re-run config_params.ksh to validate all your parameters.

Running './config_params.ksh validate' in /home/oracle/alcopy will perform validation only - it will not ask for parameters or re-load any parameters.

Also - config_params.ksh can be re-run if needed. When you re-run it - and use the same config file name (copy_params.txt) - it will ask if you want to use existing values or new values. Choosing to use existing values means that the existing config file values will be read in - and used as input to config_params.ksh. This is useful if you need to "tweak" certain parameters - but don't want to type in everything again.

For example: you've completed all input to config_params.ksh - and you've stored all values in copy_params.txt. You are ready to run the archive log utility - but you realize you put in the wrong start date.

You do not have to go back and re-do all values in copy_params.txt. Simply edit the copy_params.txt and remove the START_DATE line. When you run config_params.ksh again - choose "use existing values". The script will read in all existing params and validate them for you - without you having to re-input them. It will then prompt you for START_DATE (only).

Note

A parameter of particular importance is the START_DATE parameter.



This script is designed to handle copying files from a source to a target location. If this is running on a source/production database - and archive logs are being backed up/deleted by RMAN - then you may have log files "disappear" right out from under you. This would most likely happen if your START_DATE is some time in the past (a few days behind). This script does NOT do anything about that. If logs get backed up and deleted they will not be able to be moved by this script. If you start with a START_DATE close to the current time - then the copy script should be able to copy log files as they are produced. This will ensure the log files get copied to the remote ASM diskgroup before they are backed up and deleted by RMAN.

You will need to make an informed decision about how to restore and/or move the archive logs if they get deleted/backed up. For example - you may need to revert back to using an altnames file on the target server - and restore the files from RMAN on the target/nonprod server using RMAN.

If you wish to restore the files to production - and use the archivelog_copy script - that may be possible. But remember - the files may get backed up and deleted again by the archive log backup job(s). The script is not designed to restore archive logs from RMAN.

Once you have all the parameters filled out - you are ready to execute the script.

Execution
The archive log copy script/utility should be launched/executed with launch_alcopy.ksh.



The main script is 'archivelog_copy.ksh'.  The archivelog_copy.ksh is meant to be run in nohup.  It should never be run interactively.  Using the launch_alcopy.ksh script ensures that archivelog_copy.ksh is run in nohup.  In addition, launch_alcopy.ksh allows you to pass in how many 'instances' or parallel runs of archivelog_copy.ksh you would like to run.



For example:

./launch_alcopy.ksh 2   <<<<<<< This will run two "threads" or instances of archivelog_copy.ksh

When you use launch_alcopy.ksh - stdout of archivelog_copy.ksh is recorded to a log file.  If there are multiple instances/runs - then there will be multiple log files.

Example:

'./launch_alcopy.ksh 2' will produce log files:  archivelog_copy_1.log and archivelog_copy_2.log in /home/oracle/alcopy.  Each log file will contain information about logs it's copied/operated on.

Things to Note (about execution):
Once the script starts running - it will query v$archived log on the source database and determine what logs it needs to copy/ship for each thread.

The script will create a file named: copy_logseqs_th<thread#>.txt (where thread# is the actual number of the thread).

For example on a three-node RAC database.  There will be three files named, copy_logseqs_th1.txt, copy_logseqs_th1.txt, copy_logseqs_th.txt.



These files will be populated with the sequence#s and names of logs than need to be copied/shipped.  The script will iterate/loop over these files, sending them one-by-one - one file from each thread at a time.

Note

File Format

 

The lines/entries for the files look like this:

<statcode>:sequence#:<full path and name of file to copy>

...

<statcode>:sequence#:<full path and name of file to copy>

<statcode> will be one of the following:
C for <C>opy - this file needs to be copied to remote DG
I for <I>n flight - this file is currently being copied (not finished)
S for <S>ent or success - file was copied successfully
F for <F>ailed - file copy failed.


DO NOT EDIT OR REMOVE the copy_logseqs_th<thread#>.txt files.  If you do - you will cause the copy script to lose track of what it's sent and what it needs to send.

Failed files will not be re-tried.  It is possible to retry them semi-manually - that process will be detailed in the "Retry Failures" section below.

Failure notifications will be emailed for every 20 failed files to the EMAIL address listed in the parameter file.

Once the copy script has sent all files in the copy_logseqs_th<thread#>.txt file - it will query v$archived_logs to see if there are new/additional files to be sent (since it last queried/populated the file).  If there are additional files for that thread that need to be sent, they will be appended to copy_logseqs_th<thread#>.txt with a <statcode> of 'C' (to be copied).

Once the copy script catches up on all threads (gets current) - it will sleep for the specified sleep time - then wake up and repeat the above processes.

Note

Note

 

As files are successfully copied/sent - they are put in the <TARGET_DG>/temparch directory on the remote DG or <TARGET_DIR> on your destination host. For ASM, they are renamed to a short name. Same name as the original file - but without all the OMF "numbers" at the end. The files are also given a suffix of ".arc". There are a few reasons for this. asmcmd cp command to a remote DG has some weird rules about not creating an exact same-named file on the remote DG (can't be same name as source). ASM also has file name (character) limits. Shortening the name and adding ".arc" on the end identifies these as copies of the original logs. RMAN does not care what they are named. When you catalog the files - RMAN will look at the file headers to determine sequence#s, DBID, etc. They will work just fine for log apply on a standby or remote DB that needs recovery.

Stopping Execution (gracefully)
Its not a good idea to kill -9 the script since the archivelog_copy.ksh script is running continuously in the background - and since it could be copying a file (in flight).

The script has a built-in mechanism to perform a graceful stop.   Perform the following in the same directory as archivelog_copy.ksh:

Note

Stop

touch "stop.txt"

This will inform the script (all running instances) that you wish to stop the archivelog_copy.ksh script.



Stop the alcopy_watcher.ksh:



Perform a kill -9 on alcopy_watcher.ksh (this is the watcher program - not the actual copy program):

oracle@vailcodb5 /home/oracle/alcopy
07:51:41 : ps -ef | grep alcopy_watcher.ksh
oracle    59720      1  0 07:43 pts/8    00:00:00 /bin/ksh /home/oracle/alcopy/alcopy_watcher.ksh 4 spmlgl12
oracle    88824  76631  0 07:51 pts/8    00:00:00 grep --color=auto alcopy_watcher.ksh
oracle@vailcodb5 /home/oracle/alcopy
07:51:47 : kill -9 59720
oracle@vailcodb5 /home/oracle/alcopy


Retrying Failures
First stop the script from running the method outlined in "Stopping Execution (gracefully)" above.

Fix the reason for the failures (for example: ran out of space on remote DG, network issue, sys password changed, etc.)

Carefully edit the copy_logseqs_th<thread#>.txt (for each thread) - and change all the F: status codes to C:.   Do not remove lines or change anything but the F: to C:.

Start up the script (in nohup) again.  It will re-process the (formerly) F: files.

Stopping/Resuming
It is possible to stop the copy script and have it pick up where it left off.  

The processing of archivelog_copy.ksh is predicated on the idea that the copy_logseqs_th<thread#>.txt are left intact.  It is possible to pause/resume the script just by stopping and re-starting it.  The log files/sequences are stored in ascending order in copy_logseqs_th<thread#>.txt.  It is possible to edit the file (for retrying failures for example) to manipulate how the copy program behaves.  If you choose to do so - gracefully stop the copy first, carefully edit, then re-start.

If log sequences/names are manually added to copy_logseqs_th<thread#>.txt - be careful.  If the sequences are out of order, the copy script could behave strangely (re-sending files, skipping, etc.).

After the copy is completed - you may wish to retain the copy_logseqs_th<thread#>.txt files for a while.  If it is necessary to resume copying for some reason - these files will be necessary to resume.