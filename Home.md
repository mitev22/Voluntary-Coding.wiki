Welcome to the Voluntary-Coding wiki!
	1.	fill_timesheets(): Finds the template file, identifies the month from the template, and creates a folder for the month.For each CSV log file in the base folder, it calls fill_timesheet() to process the timesheet data.
	2.	fill_timesheet(): Moves the CSV log file into the month folder. Extracts the consultant’s name and data from the log file, then uses a copy of the template file (renamed with the consultant’s name) to insert the extracted data into the correct cells.
	3.	Helper Functions: get_consultant_name(): Extracts the consultant’s name from the CSV filename. 
              * extract_data_from_csv(): Retrieves data values from the last row of the CSV file. 
              * update_timesheet_data(): Fills in data values from the CSV into specific cells of the copied Excel template, adjusting based on available cell space. 
              * rename_template_file(): Creates a new filename for the template, including the consultant’s name.
              * get_month(): Converts the French month name in the template to English for folder organisation.
              * get_template_file_path(): Finds the Excel template file in the base folder.
	4.	French-to-English Month Dictionary: Maps French month names (as they appear in the template) to English equivalents, helping categorise the timesheets by month.
