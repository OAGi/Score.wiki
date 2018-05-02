We will use 3 numbering fields to number the releases.

* The first number indicates significant improvements or changes that may contain backward incompatibility changes to the application logic and/or database schema. The term 'significant' is fuzzy. The release may indeed contain no database change. When the first number increases we'll always provide a new database docker image, a new application docker image, and a data migration script.

* The second number indicates changes that involve database updates within the first number. When this second number increases, we'll always provide a new  database docker image, a new application docker image, and a data migration script.

* The third number indicates changes only to the application within the first and second number combination. When this third number increases, only a new application docker image is provided. If this last number is not present, assume 0.

Example A.
* Release 1.0.0 => the first release. Database image and tag 1.0.0 and application docker image with tag 1.0.0 are available.
* Release 1.0.1 => minor bug fixes, enhancements to the first release. No database upgrade. Application docker image with tag 1.0.1 will be available. It is supposed to use the database image with tag 1.0.0.
* Release 1.2.0 => There are some changes that requires changes to the database. Database docker image and application docker image with tag 1.2.0 will be available. A data migration script from 1.0.0 to 1.2.0 will be available.
* Release 1.2.1 => minor bug fixes, enhancements to the 1.2.0 release. No database upgrade. Application docker image with tag 1.0.1 will be available. It is supposed to use the database image with tag 1.2.0.
* Release 1.3.0 => There are some changes that requires changes to the database. Database docker image and application docker image with tag 1.3.0 will be available. A data migration script from 1.2.0 to 1.3.0 will be available.
* Release 2.0.0 => There are some changes determined to be significant improvements. Database docker image and application docker image with tag 2.0.0 will be available. A data migration script from 1.3.0 to 2.0.0 will be available.



