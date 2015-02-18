To achieve the screen-pop of a long, customized URL for inbound calls, we had to make some modifications to the stock install of GoAutoDial.

### Database Changes and Data Storage
To allow us to keep as stock as possible, we went for embedding things in the "comment" section of a lead.

_This also required us to change the "comments" field in the "vicidial_list" table from varchar to TEXT to make sure our URL doesn't get cut off if it is over the default comment length._

_As far as we can tell, this doesn't seem to have broken anything._

### Toolbar Details
The toolbar uses RegEx to pattern match for the following in the comments when they come to us:

    \|\|A1_POPURL:(.+)\|A1_ORDID:(.+)\|A1_FULLNAME:(.+)\|A1_REJECTREASON:(.+)\|A1_ORDERSTATUS:(.+)\|A1_STOCKSTATUS:(.+)\|A1_WISPER:(.*)\|A1_VERIFIED:(.+)\|\|

A lot of these variables are currently ignored, but all of them apart from A1_WISPER need to have some kind of value for the RegEx to report a match.

On answering the call, the toolbar will open the URL in A1_POPURL in either Chrome or Firefox (_depending on the settings value "Use Chrome"_).

## Setting the variables

### AGI Script
For us, the Asterisk variables are set per-call in the AGI script doing the smart IVR function.

For example, using [PAGI](https://github.com/marcelog/PAGI) you can set them like this:

	$this->agi->setVariable('A1_POPURL', $url);
	$this->agi->setVariable('A1_ORDID', 'false');
	$this->agi->setVariable('A1_REJECTREASON', 'false');
	$this->agi->setVariable('A1_ORDERSTATUS', 'false');
	$this->agi->setVariable('A1_STOCKSTATUS', 'false');
	$this->agi->setVariable('A1_FULLNAME', 'false');
	$this->agi->setVariable('A1_HOUSENUMBER', 'false');
	$this->agi->setVariable('A1_POSTCODE', 'false');
	$this->agi->setVariable('A1_WISPER', '');
	$this->agi->setVariable('A1_VERIFIED', 'false');

### agi-VDAD_ALL_inbound.agi

To pass the variables from Asterisk into Vicidial, we need to modify on of the bundles AGI scripts to write to the comments field.

Here is our example diff:

	diff --git a/agi-VDAD_ALL_inbound.agi b/agi-VDAD_ALL_inbound.agi
	index bdccff6..51787f0 100755
	--- a/agi-VDAD_ALL_inbound.agi
	+++ b/agi-VDAD_ALL_inbound.agi
	@@ -604,6 +604,9 @@ if ( ($call_handle_method =~ /^CID/) || ($call_handle_method =~ /^VID/) )
	        if (length($pin)>0) {$callerid = $pin;}
	
	
	+$VLcomments = ' ||A1_POPURL:' . $AGI->get_variable('A1_POPURL') . '|A1_ORDID:' . $AGI->get_variable('A1_ORDID') . '|A1_FULLNAME:' . $AGI->get_variable('A1_FULLNAME') . '|A1_REJECTREASON:' .  $AGI->get_variable('A1_REJECTREASON') . '|A1_ORDERSTATUS:' . $AGI->get_variable('A1_ORDERSTATUS') . '|A1_STOCKSTATUS:' . $AGI->get_variable('A1_STOCKSTATUS') . '|A1_WISPER:' . $AGI->get_variable('A1_WISPER') . '|A1_VERIFIED:' . $AGI->get_variable('A1_VERIFIED') . '|| ';
	+
	+
	 if ($call_handle_method =~ /^ANI/)
	        {
	        $phone_number='';