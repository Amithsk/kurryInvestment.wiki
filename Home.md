Welcome to the kurryInvestment wiki!

My journey during the development of dream project 

How i handled the matching of data done?
  The scrapped data from website had an issue,for few table the line number was present but other tables the line number is missing.This means the data was under different tables,so what to do now ?
Scan the scrapped data's,match the data with the help of regex and assign to  correct tables.
To match the data,re.match() was used things was looking good then hit a road block.
The match function was matching the line no and date data value boom,everything was upside down.
match() function checks for the first elements ,if it finds will return success
 For example line no regex was '\d' and for date it was '\d/\d/\d'
Since the first elements was numeric,the match will return success.
match will not check for the entire data
Then comes savior,re.fullmatch() this function will check for  entire regex and make sure the entire pattern is matched

