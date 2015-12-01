Check current activity: 

    SELECT datname,usename,procpid,client_addr,waiting,query_start,current_query FROM pg_stat_activity ;
Kill transaction:

    SELECT pg_cancel_backend(process_id_num);