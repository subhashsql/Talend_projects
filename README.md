The Jpeg file tfilelist shows the steps required to copy/move file with similar extention and schema from local hard disk to a different folder or database server.
step1 is to load the flatfile/csv file to the designer window and load a initial load to a dbserver or other destination filesystem
step 2 bring tfilelist component to the designer window configure it to the file extention required
step3 in the flatfile configuration basic settings> filename /stream tab configure the file path to "tfilelist currentfilepath"
step4 introduce a tunite component and configure it, check the schema of the flatfile and output here
step4 check the destination filesystem schema and input file schema and run the job
