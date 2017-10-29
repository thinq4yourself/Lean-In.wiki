> More to come. Branching some content from [Behavior Tracking](https://github.com/canso/BatPhone/wiki/Behavior-Tracking) and adding Warehouse and web app (admin v2). 

### Warehouse

#### I. Heroku Datasource
- [heroku-postgres-627c2576 :: navy](https://postgres.heroku.com/databases/heroku-postgres-627c2576-heroku-postgresql-navy)

#### II. Segment Warehouse
- [`studioconnect-live`](https://segment.com/studioconnect-live/warehouses/setup/finish/UDVWG85Yxh)  

#### III. Reporting tool
- [Wagon dashboards](https://app.wagonhq.com/team/studioconnect/dashboards)
  - [Download the builder](https://app.wagonhq.com/download)

#### IV. Import routine
In order to import data from Firebase to Postgres, we need to grab the backed up data from Firebase which is in json format, stored in S3, and run it through an import routine somewhere to get it into Postgres. Yuck, but below are some ideas (solutions next):

- [pgfutter](https://github.com/lukasmartinelli/pgfutter)

