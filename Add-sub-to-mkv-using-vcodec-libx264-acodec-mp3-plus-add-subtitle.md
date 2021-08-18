<p>Please see modified script a.k.a <a href="http://localhost:8080/bludit/ffmpeg-convert-mkv-using-vcodec-libx264-acodec-mp3-and-adding-subtitle-to-it-version-forever-looping" target="_blank" rel="noopener" title="new version (forever looping)">new version (forever looping)</a></p>
<p><strong>This script has features :</strong></p>
<ol>
<li>Will not overwrite files that already exist on output directory</li>
<li>Change all existing video codec to libx264 so video can played on old devices</li>
<li>Change all existing audio codec to mp3 so video can played on old devices</li>
<li>Adding subtitle to video with burn (hard sub) to video files</li>
<li>Support single files and multiple files, enhanced for mass convert</li>
</ol>
<p><strong>Crontab setting :</strong></p>
<pre class="language-bash"><code>41 11 * * *  cd /mnt/orico1/NTFS/; rm -f /var/log/crontab.log ; ./mkv2mkv_addsub_x264_compare.sh &gt;&gt; /var/log/crontab.log 2&gt;&amp;1</code></pre>
<p><strong>Note :</strong></p>
<ol>
<li>script location /mnt/orico1/NTFS/</li>
<li>script name mkv2mkv_addsub_x264_compare.sh</li>
<li>crontab log location /var/log/crontab.log, use tail -f /var/log/crontab.log to see curent log (live)</li>
<li>crontab time setting, see <a href="https://crontab.guru" target="_blank" rel="noopener" title="https://crontab.guru">https://crontab.guru</a></li>
</ol>
<p></p>
<p><strong>Scrip :<br></strong></p>
<pre class="language-bash"><code>#!/bin/bash
#
# Preparation
clear
DIR_ROOT="/mnt/orico1/NTFS/complete/complete/KOREA/0000"
DIR_OUTPUT="HASIL"
DIR_CHECK="$DIR_ROOT/$DIR_OUTPUT"
cd $DIR_ROOTmkdir -p $DIR_OUTPUT#
# Looping# will listing all *.mkv files inside present directory
for files in *.mkv; do
	# Remove filename extension
	FILENAME=$(ls -1 $files | rev | cut -c5- | rev)
	#
	# The asterix symbol * Must be outside from "filename" quote
	if [ -f $DIR_CHECK/"$FILENAME"* ];then
		# only for testing
		echo "$DIR_CHECK/$FILENAME* exist, do nothing"
	else
		# only for testing
		# echo "not exist"
		# The subtitles extension must be .srt, change to another if needed
		SUB=$FILENAME.srt
		#
		# For subtitles :
		# Font using Segoe UI Bold, Arial Bold
		# Font Size 22 pt.
		# PrimaryColour is the subtitles colour, it's using ASS hex from Aegisub, for more information please
		# refer to http://docs.aegisub.org/manual/Colour_Picker, and download Aegisub.
		# OutlineColour is the subtitles border colour.
		# For simple setting, you can also download Aegisub then setting all subtitles there and use ASS file.
		# Alternatively, you could use Aegisub to style the subtitles and then save as an ASS file. 
		# Then you wouldn't have to use force_style. Also see subtitles filter documentation and ASS Tags.
		#
		# Yellow text
		OPSI="'FontName=Segoe UI Bold,FontSize=22,PrimaryColour=&amp;H0009FAFD,OutlineColour=&amp;H00000000,WrapStyle=2,Borderstyle=1,Outline=1,Shadow=1'"
		#
		# White text
		# OPSI="'FontName=Segoe UI Bold,FontSize=22,PrimaryColour=&amp;HFFFFFF,OutlineColour=&amp;H00000000,WrapStyle=2,Borderstyle=1,Outline=1,Shadow=1'"
		#
		# ffmpeg section :
		# -y overwrite output files
		# -n never overwrite output files, this methode doesn't check the files integrity
		# - vf is video filter
		# subtitles="f=$SUB is location for subtitles file
		# will SKIP all files without without being asked to overwrite
		# force_style used because we are using .srt file (subtitle text), we don't need to use force_style if we are using ASS file as subtitle file
		# -vcodec is video codec, use copy if only want to change the container, ex: mkv to mp4 or vice versa
		# -acodec is audio codec, use copy if only want to change the container, ex: mkv to mp4 or vice versa
		#
		ffmpeg -n -i "$files" -vf subtitles="f=$SUB:force_style=$OPSI" -vcodec libx264 -acodec mp3 "$DIR_OUTPUT/${files%.mkv}-$$.mkv";
	fi
done</code></pre>
<p><strong> </strong></p>
