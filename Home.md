To use: point eclipse at http://eclipse.scylladb.com/cdt/

To build:

    mvn package

To upload:

    gsutil -m rsync -r -d releng/org.eclipse.cdt.repo/target/repository/. gs://eclipse.scylladb.com/cdt/
