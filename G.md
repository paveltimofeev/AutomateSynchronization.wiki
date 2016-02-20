<!--
login:  http://  /index.php?page=account&s=login&code=00
inbox:  http://  /index.php?page=gmail&s=home
upload: http://  /index.php?page=post&s=add

title.value should be unique, can be achieved by adding to url '?z=<random>'

<form method="post" action="index.php?page=post&amp;s=add" enctype="multipart/form-data">
  <input type="file"   name="upload" size="35">
  <input type="text"   name="source" value="" size="53">
  <input type="text"   name="title" value="" size="53">
  <textarea id="tags"  name="tags"  cols="60" rows="2" tabindex="3"></textarea>
  <input type="radio"  name="rating" value="e">Explicit
  <input type="radio"  name="rating" value="q" checked="checked">Questionable
  <input type="radio"  name="rating" value="s">Safe
  <input type="submit" name="submit" value="Upload">
</form>
-->