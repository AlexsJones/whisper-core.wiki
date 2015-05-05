Please find an example of how the API is expected to be used

```C
int linking_test_procedure(session *s,linked_session_type session_type,
    void *optargs) {
  if(session_type == E_AM_INITIATOR){
    discovery_service *ds = (discovery_service*)optargs;

    int init_port = rand() % 1000;
    port_control_service *ps = port_control_service_create(8000 + 
        init_port,
        12341,1);
    
    ac = auth_comms_create();
    ac->listener = jnx_socket_tcp_listener_create("9991",AF_INET,15);
    auth_comms_initiator_start(ac,ds,ps,s);
  }
  return 0;
}
int unlinking_test_procedure(session *s,linked_session_type session_type,
    void *optargs) {
  auth_comms_stop(ac,s);
  return 0;
}
```

```C
session_service *service = session_service_create(linking_test_procedure,
      unlinking_test_procedure);

session *os;

session_state e = session_service_create_session(service,&os);

JNXCHECK(session_service_session_is_linked(service,&os->session_guid) == 0);

JNXCHECK(session_is_active(os) == 0);

session_service_link_sessions(service,E_AM_INITIATOR,
      ds,&(*os).session_guid,local,remote_peer);

 JNXCHECK(session_is_active(os) == 1);

session_write_message(os,"Hello with encryption!");

session_service_unlink_sessions(service,E_AM_INITIATOR,
      ds,&(*os).session_guid);

JNXCHECK(session_is_active(os) == 0);
  
JNXCHECK(session_service_session_is_linked(service,&os->session_guid) == 0);

```