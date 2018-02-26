To use: point eclipse at http://eclipse.scylladb.com/cdt/

To update:

    mvn package
    gsutil -m rsync -r -d releng/org.eclipse.cdt.repo/target/repository/. gs://eclipse.scylladb.com/cdt/
