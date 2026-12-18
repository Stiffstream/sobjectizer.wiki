Жесткая проверка доступности событий в состояниях агентов

# Мотивация

Одной из ключевых особенностей SObjectizer является то, что если событие не разрешено к обработке в текущем состоянии агента, то это событие просто игнорируется и никаких действий не происходит. Например, пусть есть агент, который обладает двумя состояниями: st_closed и st_open. В состоянии st_closed агент обрабатывает события evt_open, evt_timeout, а остальные события игнорирует. В состоянии st_open обрабатываются события evt_disconnect, evt_read и evt_write, событие evt_timeout игнорируется, а события evt_open не должно быть в принципе. В SObjectizer 4 такой агент описывается следующим образом:

```cpp
SOL4_CLASS_START( a_my_agent )
  SOL4_EVENT( evt_open )
  SOL4_EVENT( evt_disconnect )
  SOL4_EVENT( evt_timeout )
  SOL4_EVENT( evt_read )
  SOL4_EVENT( evt_write )

  SOL4_STATE_START( st_closed )
    SOL4_STATE_EVENT( evt_open )
    SOL4_STATE_EVENT( evt_timeout )
  SOL4_STATE_FINISH()

  SOL4_STATE_START( st_open )
    SOL4_STATE_EVENT( evt_disconnect )
    SOL4_STATE_EVENT( evt_read )
    SOL4_STATE_EVENT( evt_write )
  SOL4_STATE_FINISH()
SOL4_CLASS_FINISH()
```

Т.е. при описании состояния программист должен перечислить все разрешенные в данном состоянии события.

Такой подход основывается на предположении, что программист понимает, что он делает. И главное достоинство этого подхода в том, что здесь требуется минимальный набор описаний для состояния агента.

К сожалению, в подобном подходе к описанию состояний нельзя проконтролировать корректность сделанных пользователем описаний. А программисты имеют свойство ошибаться. Можно просто забыть описать событие в списке разрешенных событий состояния, что особенно плохо при сопровождении ранее написанного кем-то агента, когда агент расширяется новыми сообщениями, событиями или состояниями. Так же можно не сообразить, что какое-то событие может инициироваться в некотором состоянии агента.

Описываемое здесь предложение состоит в том, чтобы заставить программиста явно указывать, что должно происходить со всеми событиями в каждом из состояний агентов. Существует надежда на то, что подобный жесткий подход поможет решению подобных проблем за счет того, что:

* при необходимости явно вписывать имя события в каждое состояние сложнее забыть добавить нужное событие в нужное состояние;
* при расширении агента новыми событиями/состояниями сам SObjectizer будет следить за тем, чтобы новое событие было упомянуто в каждом из состояний, а каждое новое состояние определяло поведение всех событий агентов.

Для того, чтобы эти предположения оправдались необходимо делать описание класса агента, которое затем обрабатывается каким-то транслятором. Этот транслятор следит за тем, чтобы все события были определены в каждом из состояний. Если это условие нарушается, то транслятор отклоняет описание класса агента.

# Возможные подходы к организации жесткого контроля

В описываемых ниже вариантах используется описание класса агента в виде Ruby-скрипта (вообще-то конкретный формат описания не имеет значения, Ruby выбран как наиболее удобный для автора вариант).

## Вариант 1: перечисление разрешенных и запрещенных событий

Это самый простой вариант, в котором программиста заставляют перечислять все события в каждом из состояний, с указанием того, разрешено ли событие к обработке или нет.

Например, для обсуждаемого здесь примера описание класса агента могло бы иметь вид:

```rb
agent_class :a_my_agent do |c|
  ...
  c.state :st_closed do |st|
    # Перечисление разрешенных событий.
    st.enabled :evt_open, :evt_timeout

    # Перечисление запрещенных событий.
    st.disabled :evt_disconnect, :evt_read, :evt_write
  end

  c.state :st_open do |st|
    st.enabled :evt_disconnect, :evt_read, :evt_write
    st.disabled :evt_open, :evt_timeout
  end
end
```

Практически, этот вариант является ничем иным, как простым расширением использующегося сейчас в SObjectizer 4 подхода.

## Вариант 2: на первом месте инциденты событий

Данный вариант основывается на том, что событие является всего лишь следствием возникновения сообщения-инцидента. И что в первую очередь при разработке агента нужно сосредоточиться на том, какие сообщения в каком из состояний обрабатываются. Т.е., нужно описывать, какие сообщения в каком состоянии к какому событию приводят.

Описание обсуждаемого здесь класса агента может выглядеть следующим образом:

```rb
agent_class :a_my_agent do |c|
  c.msg_slot :msg_connected
  c.msg_slot :msg_disconnected
  c.msg_slot :msg_timeout
  c.msg_slot :msg_write
  c.msg_slot :msg_read

  c.state :st_closed do |st|
    st.on :msg_connected => :evt_open
    st.on :msg_disconnected => UNEXPECTED
    st.on :msg_timeout => :evt_timeout
    st.on :msg_read => IGNORE
    st.on :msg_write => IGNORE
  end

  c.state :st_open do |st|
    st.on :msg_connected => UNEXPECTED
    st.on :msg_disconnected => :evt_disconnect
    st.on :msg_timeout => IGNORE
    st.on :msg_read => :evt_read
    st.on :msg_write => :evt_write
  end
end
```

Данное описание говорит о том, что:

* агент заинтересован в получении пяти разных сообщений (msg_connected, msg_disconnected, msg_timeout, msg_write, msg_read);
* в состоянии st_closed сообщение msg_connected должно приводить к срабатыванию события evt_open, а сообщения msg_timeout к событию evt_timeout. Сообщения msg_write и msg_read в этом состоянии просто игнорируются;
* в состоянии st_open сообщение msg_disconnected должно приводить к срабатыванию события evt_disconnect, msg_read -- к событию evt_read, а msg_write -- к evt_write. Сообщение msg_timeout игнорируется;
* сообщения msg_disconnected в состоянии st_closed и msg_connected в состоянии st_open вообще не должны отсылаться агенту.

При таком подходе возможно достижение еще одного побочного эффекта: в описании класса агента не нужно отдельно описывать события агента и типы их инцидентов. Эту информацию можно вывести исходя из описаний состояний агента, т.к. в них будут перечисленны все события, которыми владеет агент.

### Слоты сообщений

Описание:

```rb
agent_class :a_my_agent do |c|
  c.msg_slot :msg_connected
  ...
end
```

говорит о том, что описывается не само сообщение, а т.н. слот сообщения. Слот -- это аналог переменной, которая во время работы агента будет содержать имя реального сообщения.

Понятие слота введено из-за того, что не все сообщения могут быть известны для агента в момент трансляции описания его класса. Например, подписка агента (т.е. имена сообщений-инцидентов) определяется непосредственно во время работы по каким-то алгоритмам или параметрам конфигурации. В этом случае слот должен быть определен во время работы агента. При этом агент определяет значение своего слота, а SObjectizer автоматически обеспечивает подписку заинтересованных в этом слоте событий. Т.е. в таком варианте программист должен определять слоты сообщений, а не подписывать события агента, как в текущей версии SObjectizer 4.

Если же значение слота сообщения известно еще до запуска агента (например, агент подписывается только на собственные сообщения), то этот факт можно отразить непосредственно в описании слота. Например:

```rb
agent_class :a_my_agent do |c|
  c.msg_slot :msg_connected, own_message
  c.msg_slot :msg_disconnected,
      own_message( :fields => { :reason => STRING } )
  ...
end
```

Такое описание говорит о том, что слот msg_connected будет связан с сообщением msg_connected, которым владеет сам агент типа a_my_agent. Сообщение msg_connected не имеет доступных для SOP полей. А вот сообщение msg_disconnected того же агента, связанное со слотом msg_disconnected, имеет строковое поле reason, которое доступно для SOP. Т.е. эти описания эквивалентны описаниями в SObjectizer 4:

```cpp
SOL4_CLASS_START( a_my_agent )
  SOL4_MSG_START( msg_connected, a_my_agent::msg_connected )
  SOL4_MSG_FINISH()

  SOL4_MSG_START( msg_disconnected, a_my_agent::msg_disconnected )
    SOL4_MSG_FIELD( reason )
  SOL4_MSG_FINISH()
  ...
SOL4_CLASS_FINISH()
```

# Примеры использования предложенных подходов для реального большого агента

Для демонстрации описанных выше вариантов решения проблемы был взят один из самых больших агентов, которые приходилось разрабатывать автору. Для него были сделаны описания в соотвествии с каждым из предложенных вариантов.

Исходное описание агента в SObjectizer 4 (244 строки):

```cpp
SOL4_CLASS_START( aag_3::smpp_smsc::a_channel_t )

   SOL4_SUPER_CLASS( so_sysconf_2::agent_with_fatal_state_t )

   SOL4_MSG_START( msg_bind_resp_timeout,
      aag_3::smpp_smsc::a_channel_t::msg_bind_resp_timeout )

      SOL4_MSG_CHECKER( a_channel_t::msg_bind_resp_timeout::check )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_check_channel_activity,
      aag_3::smpp_smsc::a_channel_t::msg_check_channel_activity )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_shutdown,
      aag_3::smpp_smsc::a_channel_t::msg_shutdown )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_unbind_resp_timeout,
      aag_3::smpp_smsc::a_channel_t::msg_unbind_resp_timeout )
      SOL4_MSG_CHECKER( a_channel_t::msg_unbind_resp_timeout::check )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_reconnect,
      aag_3::smpp_smsc::a_channel_t::msg_reconnect )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_tell_state,
      aag_3::smpp_smsc::a_channel_t::msg_tell_state )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_operation_timer,
      aag_3::smpp_smsc::a_channel_t::msg_operation_timer )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_imit_deliver,
         aag_3::smpp_smsc::a_channel_t::msg_imit_deliver )
      SOL4_MSG_FIELD( m_count )
      SOL4_MSG_FIELD( m_sequence_number )
      SOL4_MSG_FIELD( m_source_addr )
      SOL4_MSG_FIELD( m_dest_addr )
      SOL4_MSG_FIELD( m_data )
      SOL4_MSG_FIELD( m_dcs )
      SOL4_MSG_FIELD( m_esm_class )
      SOL4_MSG_FIELD( m_protocol_id )

      SOL4_MSG_CHECKER( a_channel_t::msg_imit_deliver::check )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_imit_delivery_receipt,
         aag_3::smpp_smsc::a_channel_t::msg_imit_delivery_receipt )
      SOL4_MSG_FIELD( m_short_message )
      SOL4_MSG_FIELD( m_message_id )
      SOL4_MSG_FIELD( m_message_state )
      SOL4_MSG_FIELD( m_network_error_code )

      SOL4_MSG_CHECKER( a_channel_t::msg_imit_delivery_receipt::check )
   SOL4_MSG_FINISH()

   SOL4_MSG_START( msg_imitation_mode,
         aag_3::smpp_smsc::a_channel_t::msg_imitation_mode )

      SOL4_MSG_FIELD( m_submit_sm_resp_command_status )
      SOL4_MSG_FIELD( m_message_id )

      SOL4_MSG_CHECKER( a_channel_t::msg_imitation_mode::check )
   SOL4_MSG_FINISH()

   MBAPI3_ROUTER_SOL4_MSG( msg_query_state,
      aag_3::smpp_smsc::a_channel_t::msg_query_state )

   MBAPI3_ROUTER_SOL4_MSG( msg_send,
      aag_3::smpp_smsc::a_channel_t::msg_send )

   SOL4_MSG_START( msg_update_gemont_data,
         aag_3::smpp_smsc::a_channel_t::msg_update_gemont_data )
   SOL4_MSG_FINISH()

   SOL4_EVENT( evt_start )
   SOL4_EVENT_STC( evt_client_connected,
      so_4::rt::comm::msg_client_connected )
   SOL4_EVENT_STC( evt_client_disconnected,
      so_4::rt::comm::msg_client_disconnected )
   SOL4_EVENT_STC( evt_bind_resp_timeout,
      aag_3::smpp_smsc::a_channel_t::msg_bind_resp_timeout )
   SOL4_EVENT_STC( evt_connect_fail,
      so_4::rt::comm::msg_fail )
   SOL4_EVENT_STC( evt_raw_package,
      so_4::rt::comm::msg_raw_package )
   SOL4_EVENT( evt_check_channel_activity )
   SOL4_EVENT( evt_shutdown_when_unbound )
   SOL4_EVENT( evt_shutdown_when_bound )
   SOL4_EVENT( evt_disconnection_when_wait_unbind )
   SOL4_EVENT_STC( evt_unbind_resp_timeout,
      aag_3::smpp_smsc::a_channel_t::msg_unbind_resp_timeout )

   SOL4_EVENT_STC( evt_query_state_when_unbound,
      aag_3::smpp_smsc::a_channel_t::msg_query_state )
   SOL4_EVENT( evt_tell_state_when_unbound )
   SOL4_EVENT_STC( evt_query_state_when_bound,
      aag_3::smpp_smsc::a_channel_t::msg_query_state )
   SOL4_EVENT( evt_tell_state_when_bound )

   SOL4_EVENT_STC( evt_send,
      aag_3::smpp_smsc::a_channel_t::msg_send )
   SOL4_EVENT_STC( evt_send_when_unbound,
      aag_3::smpp_smsc::a_channel_t::msg_send )

   SOL4_EVENT( evt_reconnect )
   SOL4_EVENT( evt_operation_timer )
   SOL4_EVENT_STC( evt_imit_deliver,
      aag_3::smpp_smsc::a_channel_t::msg_imit_deliver )
   SOL4_EVENT_STC( evt_imit_delivery_receipt,
      aag_3::smpp_smsc::a_channel_t::msg_imit_delivery_receipt )
   SOL4_EVENT_STC( evt_imitation_mode_when_closed,
      aag_3::smpp_smsc::a_channel_t::msg_imitation_mode )
   SOL4_EVENT_STC( evt_imitation_mode_when_bound,
      aag_3::smpp_smsc::a_channel_t::msg_imitation_mode )
   SOL4_EVENT_STC( evt_send_when_imitation_mode,
      aag_3::smpp_smsc::a_channel_t::msg_send )

   SOL4_EVENT( evt_update_gemont_data )

   SOL4_INITIAL_STATE( st_closed )

   SOL4_STATE_START( st_closed )
      SOL4_STATE_EVENT( evt_start )
      SOL4_STATE_EVENT( evt_client_connected )
      SOL4_STATE_EVENT( evt_connect_fail )
      SOL4_STATE_EVENT( evt_shutdown_when_unbound )
      SOL4_STATE_EVENT( evt_query_state_when_unbound )
      SOL4_STATE_EVENT( evt_tell_state_when_unbound )
      SOL4_STATE_EVENT( evt_send_when_unbound )
      SOL4_STATE_EVENT( evt_imit_deliver )
      SOL4_STATE_EVENT( evt_imit_delivery_receipt )
      SOL4_STATE_EVENT( evt_imitation_mode_when_closed )

      SOL4_STATE_EVENT( evt_update_gemont_data )

      SOL4_STATE_ON_ENTER( on_enter_st_closed )
   SOL4_STATE_FINISH()

   SOL4_STATE_START( st_open )
      SOL4_STATE_EVENT( evt_client_disconnected )
      SOL4_STATE_EVENT( evt_bind_resp_timeout )
      SOL4_STATE_EVENT( evt_raw_package )
      SOL4_STATE_EVENT( evt_check_channel_activity )
      SOL4_STATE_EVENT( evt_shutdown_when_unbound )
      SOL4_STATE_EVENT( evt_query_state_when_unbound )
      SOL4_STATE_EVENT( evt_tell_state_when_unbound )
      SOL4_STATE_EVENT( evt_send_when_unbound )
      SOL4_STATE_EVENT( evt_imit_deliver )
      SOL4_STATE_EVENT( evt_imit_delivery_receipt )

      SOL4_STATE_EVENT( evt_update_gemont_data )

      SOL4_STATE_ON_ENTER( on_enter_st_open )
   SOL4_STATE_FINISH()

   SOL4_STATE_START( st_bound_tx )
      SOL4_STATE_EVENT( evt_client_disconnected )
      SOL4_STATE_EVENT( evt_raw_package )
      SOL4_STATE_EVENT( evt_check_channel_activity )
      SOL4_STATE_EVENT( evt_shutdown_when_bound )
      SOL4_STATE_EVENT( evt_query_state_when_bound )
      SOL4_STATE_EVENT( evt_tell_state_when_bound )
      SOL4_STATE_EVENT( evt_send )
      SOL4_STATE_EVENT( evt_reconnect )
      SOL4_STATE_EVENT( evt_operation_timer )
      SOL4_STATE_EVENT( evt_imit_deliver )
      SOL4_STATE_EVENT( evt_imit_delivery_receipt )
      SOL4_STATE_EVENT( evt_imitation_mode_when_bound )

      SOL4_STATE_EVENT( evt_update_gemont_data )

      SOL4_STATE_ON_ENTER( on_enter_st_bound_tx )
   SOL4_STATE_FINISH()

   SOL4_STATE_START( st_bound_rx )
      SOL4_STATE_EVENT( evt_client_disconnected )
      SOL4_STATE_EVENT( evt_raw_package )
      SOL4_STATE_EVENT( evt_check_channel_activity )
      SOL4_STATE_EVENT( evt_shutdown_when_bound )
      SOL4_STATE_EVENT( evt_query_state_when_bound )
      SOL4_STATE_EVENT( evt_tell_state_when_bound )
      SOL4_STATE_EVENT( evt_reconnect )
      SOL4_STATE_EVENT( evt_operation_timer )
      SOL4_STATE_EVENT( evt_imit_deliver )
      SOL4_STATE_EVENT( evt_imit_delivery_receipt )
      SOL4_STATE_EVENT( evt_imitation_mode_when_bound )

      SOL4_STATE_EVENT( evt_update_gemont_data )

      SOL4_STATE_ON_ENTER( on_enter_st_bound_rx )
   SOL4_STATE_FINISH()

   SOL4_STATE_START( st_bound_trx )
      SOL4_STATE_EVENT( evt_client_disconnected )
      SOL4_STATE_EVENT( evt_raw_package )
      SOL4_STATE_EVENT( evt_check_channel_activity )
      SOL4_STATE_EVENT( evt_shutdown_when_bound )
      SOL4_STATE_EVENT( evt_send )
      SOL4_STATE_EVENT( evt_query_state_when_bound )
      SOL4_STATE_EVENT( evt_tell_state_when_bound )
      SOL4_STATE_EVENT( evt_reconnect )
      SOL4_STATE_EVENT( evt_operation_timer )
      SOL4_STATE_EVENT( evt_imit_deliver )
      SOL4_STATE_EVENT( evt_imit_delivery_receipt )
      SOL4_STATE_EVENT( evt_imitation_mode_when_bound )

      SOL4_STATE_EVENT( evt_update_gemont_data )

      SOL4_STATE_ON_ENTER( on_enter_st_bound_trx )
   SOL4_STATE_FINISH()

   SOL4_STATE_START( st_wait_unbind_resp )
      SOL4_STATE_EVENT( evt_disconnection_when_wait_unbind )
      SOL4_STATE_EVENT( evt_unbind_resp_timeout )
      SOL4_STATE_EVENT( evt_raw_package )
      SOL4_STATE_EVENT( evt_send_when_unbound )
      SOL4_STATE_EVENT( evt_tell_state_when_unbound )

      SOL4_STATE_EVENT( evt_update_gemont_data )

      SOL4_STATE_ON_ENTER( on_enter_st_wait_unbind_resp )
   SOL4_STATE_FINISH()

   SOL4_STATE_START( st_imitation_mode )
      SOL4_STATE_EVENT( evt_shutdown_when_unbound )
      SOL4_STATE_EVENT( evt_imit_deliver )
      SOL4_STATE_EVENT( evt_imit_delivery_receipt )
      SOL4_STATE_EVENT( evt_send_when_imitation_mode )

      SOL4_STATE_EVENT( evt_update_gemont_data )

      SOL4_STATE_EVENT( evt_imitation_mode_when_closed )
   SOL4_STATE_FINISH()

   SOL4_STATE_START( st_shutdown )
      SOL4_STATE_ON_ENTER( on_enter_st_shutdown )
   SOL4_STATE_FINISH()

SOL4_CLASS_FINISH()
```

Описание агента с помощью первого варианта (318 строк):

```rb
agent_class :'aag_3::smpp_smsc::a_channel_t' do |c|

  c.super_class :'so_sysconf_2::agent_with_fatal_state_t'

  c.msg :msg_bind_resp_timeout, own_message( :checker => true )

  c.msg :msg_check_channel_activity, own_message
  c.msg :msg_shutdown, own_message

  c.msg :msg_unbind_resp_timeout, own_message( :checker => true )

  c.msg :msg_reconnect, own_message

  c.msg :msg_tell_state, own_message

  c.msg :msg_operation_timer, own_message

  c.msg :msg_imit_deliver,
      own_message( :checker => true,
          :fields => fields(
              :m_count => UINT,
              :m_sequence_number => UINT,
              :m_source_addr => STRING,
              :m_dest_addr => STRING,
              :m_data => STRING,
              :m_dcs => UCHAR,
              :m_esm_class => UCHAR,
              :m_protocol_id => UCHAR ) )
  c.msg :msg_imit_delivery_receipt,
      own_message( :checker => true,
          :fields => fields(
              :m_short_message => STRING,
              :m_message_id => STRING,
              :m_message_state => UCHAR,
              :m_network_error_code => STRING ) )

  c.msg :msg_imitation_mode,
      own_message( :checker => true,
          :fields => fields(
              :m_submit_sm_resp_command_status => UINT,
              :m_message_id => STRING ) )

  c.msg :msg_query_state, own_mbapi_message
  c.msg :msg_send, own_mbapi_message

  c.msg :msg_update_gemont_data, own_message

  c.event :evt_start
  c.event :evt_client_connected, of_type( :'so_4::rt::comm::msg_client_connected' )
  c.event :evt_client_disconnected, of_type( :'so_4::rt::comm::msg_client_disconnected' )
  c.event :evt_bind_resp_timeout, of_msg( :msg_bind_resp_timeout )
  c.event :evt_connect_fail, of_type( :'so_4::rt::comm::msg_fail' )
  c.event :evt_raw_package, of_type( :'so_4::rt::comm::msg_raw_package' )
  c.event :evt_check_channel_activity
  c.event :evt_shutdown_when_unbound
  c.event :evt_shutdown_when_bound
  c.event :evt_disconnection_when_wait_unbind
  c.event :evt_unbind_resp_timeout, of_msg( :msg_unbind_resp_timeout )
  c.event :evt_query_state_when_unbound, of_msg( :msg_query_state )
  c.event :evt_tell_state_when_unbound
  c.event :evt_query_state_when_bound, of_msg( :msg_query_state )
  c.event :evt_tell_state_when_bound
  c.event :evt_send, of_msg( :msg_send )
  c.event :evt_send_when_unbound, of_msg( :msg_send )
  c.event :evt_reconnect
  c.event :evt_operation_timer
  c.event :evt_imit_deliver, of_msg( :msg_imit_deliver )
  c.event :evt_imit_delivery_receipt, of_msg( :msg_imit_delivery_receipt )
  c.event :evt_imitation_mode_when_closed, of_msg( :msg_imitation_mode )
  c.event :evt_imitation_mode_when_bound, of_msg( :msg_imitation_mode )
  c.event :evt_send_when_imitation_mode, of_msg( :msg_send )
  c.event :evt_update_gemont_data

  c.initial_state :st_closed

  c.state :st_closed do |st|
    st.enabled :evt_start,
        :evt_client_connected,
        :evt_connect_fail,
        :evt_shutdown_when_unbound,
        :evt_query_state_when_unbound,
        :evt_tell_state_when_unbound,
        :evt_send_when_unbound,
        :evt_imit_deliver,
        :evt_imit_delivery_receipt,
        :evt_imitation_mode_when_closed,
        :evt_update_gemont_data

    st.disabled :evt_client_disconnected,
        :evt_bind_resp_timeout,
        :evt_raw_package,
        :evt_check_channel_activity,
        :evt_shutdown_when_bound,
        :evt_disconnection_when_wait_unbind,
        :evt_unbind_resp_timeout,
        :evt_query_state_when_bound,
        :evt_tell_state_when_bound,
        :evt_send,
        :evt_reconnect,
        :evt_operation_timer,
        :evt_imitation_mode_when_bound,
        :evt_send_when_imitation_mode

    st.on_enter :on_enter_st_closed
  SOL4_STATE_FINISH()

  c.state :st_open do |st|
    st.enabled :evt_client_disconnected,
        :evt_bind_resp_timeout,
        :evt_raw_package,
        :evt_check_channel_activity,
        :evt_shutdown_when_unbound,
        :evt_query_state_when_unbound,
        :evt_tell_state_when_unbound,
        :evt_send_when_unbound,
        :evt_imit_deliver,
        :evt_imit_delivery_receipt,
        :evt_update_gemont_data

    st.disabled :evt_start,
        :evt_client_connected,
        :evt_connect_fail,
        :evt_shutdown_when_bound,
        :evt_disconnection_when_wait_unbind,
        :evt_unbind_resp_timeout,
        :evt_query_state_when_bound,
        :evt_tell_state_when_bound,
        :evt_send,
        :evt_reconnect,
        :evt_operation_timer,
        :evt_imitation_mode_when_closed,
        :evt_imitation_mode_when_bound,
        :evt_send_when_imitation_mode

    st.on_enter :on_enter_st_open
  SOL4_STATE_FINISH()

  c.state :st_bound_tx do |st|
    st.enabled :evt_client_disconnected,
        :evt_raw_package,
        :evt_check_channel_activity,
        :evt_shutdown_when_bound,
        :evt_query_state_when_bound,
        :evt_tell_state_when_bound,
        :evt_send,
        :evt_reconnect,
        :evt_operation_timer,
        :evt_imit_deliver,
        :evt_imit_delivery_receipt,
        :evt_imitation_mode_when_bound,
        :evt_update_gemont_data

    st.disabled :evt_start,
        :evt_client_connected,
        :evt_bind_resp_timeout,
        :evt_connect_fail,
        :evt_shutdown_when_unbound,
        :evt_query_state_when_unbound,
        :evt_tell_state_when_unbound,
        :evt_send_when_unbound,
        :evt_imitation_mode_when_closed,
        :evt_send_when_imitation_mode

    st.on_enter :on_enter_st_bound_tx
  end

  c.state :st_bound_rx do |st|
    st.enabled :evt_client_disconnected,
        :evt_raw_package,
        :evt_check_channel_activity,
        :evt_shutdown_when_bound,
        :evt_query_state_when_bound,
        :evt_tell_state_when_bound,
        :evt_reconnect,
        :evt_operation_timer,
        :evt_imit_deliver,
        :evt_imit_delivery_receipt,
        :evt_imitation_mode_when_bound,
        :evt_update_gemont_data

    st.disabled :evt_start
        :evt_client_connected
        :evt_bind_resp_timeout
        :evt_connect_fail
        :evt_shutdown_when_unbound
        :evt_disconnection_when_wait_unbind
        :evt_unbind_resp_timeout
        :evt_query_state_when_unbound
        :evt_tell_state_when_unbound
        :evt_send_when_unbound
        :evt_imitation_mode_when_closed
        :evt_send_when_imitation_mode

    st.on_enter :on_enter_st_bound_rx
  end

  c.state :st_bound_trx do |st|
    st.enabled :evt_client_disconnected,
        :evt_raw_package,
        :evt_check_channel_activity,
        :evt_shutdown_when_bound,
        :evt_query_state_when_bound,
        :evt_tell_state_when_bound,
        :evt_send,
        :evt_reconnect,
        :evt_operation_timer,
        :evt_imit_deliver,
        :evt_imit_delivery_receipt,
        :evt_imitation_mode_when_bound,
        :evt_update_gemont_data

    st.disabled :evt_start,
        :evt_client_connected,
        :evt_bind_resp_timeout,
        :evt_connect_fail,
        :evt_shutdown_when_unbound,
        :evt_query_state_when_unbound,
        :evt_tell_state_when_unbound,
        :evt_send_when_unbound,
        :evt_imitation_mode_when_closed,
        :evt_send_when_imitation_mode

    st.on_enter :on_enter_st_bound_trx
  end

  c.state :st_wait_unbind_resp do |st|
    st.enabled :evt_disconnection_when_wait_unbind,
        :evt_unbind_resp_timeout,
        :evt_raw_package,
        :evt_send_when_unbound,
        :evt_tell_state_when_unbound,
        :evt_update_gemont_data

    st.disabled :evt_start,
        :evt_client_connected,
        :evt_client_disconnected,
        :evt_bind_resp_timeout,
        :evt_connect_fail,
        :evt_check_channel_activity,
        :evt_shutdown_when_unbound,
        :evt_shutdown_when_bound,
        :evt_query_state_when_unbound,
        :evt_query_state_when_bound,
        :evt_tell_state_when_bound,
        :evt_send,
        :evt_send_when_unbound,
        :evt_reconnect,
        :evt_operation_timer,
        :evt_imit_deliver,
        :evt_imit_delivery_receipt,
        :evt_imitation_mode_when_closed,
        :evt_imitation_mode_when_bound,
        :evt_send_when_imitation_mode

    st.on_enter :on_enter_st_wait_unbind_resp
  end

  c.state :st_imitation_mode do |st|
    st.enabled :evt_shutdown_when_unbound,
        :evt_imit_deliver,
        :evt_imit_delivery_receipt,
        :evt_send_when_imitation_mode,
        :evt_update_gemont_data,
        :evt_imitation_mode_when_closed

    st.disabled :evt_start
        :evt_client_connected
        :evt_client_disconnected
        :evt_bind_resp_timeout
        :evt_connect_fail
        :evt_raw_package
        :evt_check_channel_activity
        :evt_shutdown_when_bound
        :evt_disconnection_when_wait_unbind
        :evt_unbind_resp_timeout
        :evt_query_state_when_unbound
        :evt_tell_state_when_unbound
        :evt_query_state_when_bound
        :evt_tell_state_when_bound
        :evt_send
        :evt_send_when_unbound
        :evt_reconnect
        :evt_operation_timer
        :evt_imitation_mode_when_bound
  end

  c.state :st_shutdown do |st|
    st.disabled :evt_start,
        :evt_client_connected,
        :evt_client_disconnected,
        :evt_bind_resp_timeout,
        :evt_connect_fail,
        :evt_raw_package,
        :evt_check_channel_activity,
        :evt_shutdown_when_unbound,
        :evt_shutdown_when_bound,
        :evt_disconnection_when_wait_unbind,
        :evt_unbind_resp_timeout,
        :evt_query_state_when_unbound,
        :evt_tell_state_when_unbound,
        :evt_query_state_when_bound,
        :evt_tell_state_when_bound,
        :evt_send,
        :evt_send_when_unbound,
        :evt_reconnect,
        :evt_operation_timer,
        :evt_imit_deliver,
        :evt_imit_delivery_receipt,
        :evt_imitation_mode_when_closed,
        :evt_imitation_mode_when_bound,
        :evt_send_when_imitation_mode,
        :evt_update_gemont_data
    st.on_enter :on_enter_st_shutdown
  end
end
```

Описание агента с помощью второго варианта (246 строк):

```rb
agent_class :'aag_3::smpp_smsc::a_channel_t' do |c|

  c.super_class :'so_sysconf_2::agent_with_fatal_state_t'

  c.msg_slot :msg_start, sobjectizer_start_message

  c.msg_slot :msg_client_connected,
      of_type( :'so_4::rt::comm::msg_client_connected' )
  c.msg_slot :msg_client_disconnected,
      of_type( :'so_4::rt::comm::msg_client_disconnected' )
  c.msg_slot :msg_connect_fail,
      of_type( :'so_4::rt::comm::msg_fail' )
  c.msg_slot :msg_raw_package,
      of_type( :'so_4::rt::comm::msg_raw_package' )

  c.msg_slot :msg_bind_resp_timeout, own_message( :checker => true )

  c.msg_slot :msg_check_channel_activity, own_message
  c.msg_slot :msg_shutdown, own_message

  c.msg_slot :msg_unbind_resp_timeout, own_message( :checker => true )

  c.msg_slot :msg_reconnect, own_message

  c.msg_slot :msg_tell_state, own_message

  c.msg_slot :msg_operation_timer, own_message

  c.msg_slot :msg_imit_deliver,
      own_message( :checker => true,
          :fields => fields(
              :m_count => UINT,
              :m_sequence_number => UINT,
              :m_source_addr => STRING,
              :m_dest_addr => STRING,
              :m_data => STRING,
              :m_dcs => UCHAR,
              :m_esm_class => UCHAR,
              :m_protocol_id => UCHAR ) )
  c.msg_slot :msg_imit_delivery_receipt,
      own_message( :checker => true,
          :fields => fields(
              :m_short_message => STRING,
              :m_message_id => STRING,
              :m_message_state => UCHAR,
              :m_network_error_code => STRING ) )

  c.msg_slot :msg_imitation_mode,
      own_message( :checker => true,
          :fields => fields(
              :m_submit_sm_resp_command_status => UINT,
              :m_message_id => STRING ) )

  c.msg_slot :msg_query_state, own_mbapi_message
  c.msg_slot :msg_send, own_mbapi_message

  c.msg_slot :msg_update_gemont_data, own_message

  c.initial_state :st_closed

  c.state :st_closed do |st|
    st.on :msg_start                  => :evt_start
    st.on :msg_client_connected       => :evt_client_connected
    st.on :msg_client_disconnected    => UNEXPECTED
    st.on :msg_connect_fail           => :evt_connect_fail
    st.on :msg_raw_package            => UNEXPECTED
    st.on :msg_bind_resp_timeout      => IGNORE
    st.on :msg_check_channel_activity => IGNORE
    st.on :msg_shutdown               => :evt_shutdown_when_unbound
    st.on :msg_unbind_resp_timeout    => IGNORE
    st.on :msg_reconnect              => IGNORE
    st.on :msg_tell_state             => :evt_tell_state_when_unbound
    st.on :msg_operation_timer        => IGNORE
    st.on :msg_imit_deliver           => :evt_imit_deliver
    st.on :msg_imit_delivery_receipt  => :evt_imit_delivery_receipt
    st.on :msg_imitation_mode         => :evt_imitation_mode_when_closed
    st.on :msg_query_state            => :evt_query_state_when_unbound
    st.on :msg_send                   => :evt_send_when_unbound
    st.on :msg_update_gemont_data     => :evt_update_gemont_data

    st.on_enter :on_enter_st_closed
  end

  c.state st_open do |st|
    st.on :msg_start                  => UNEXPECTED
    st.on :msg_client_connected       => UNEXPECTED
    st.on :msg_client_disconnected    => :evt_client_disconnected
    st.on :msg_connect_fail           => UNEXPECTED
    st.on :msg_raw_package            => :evt_raw_package
    st.on :msg_bind_resp_timeout      => :evt_bind_resp_timeout
    st.on :msg_check_channel_activity => :evt_check_channel_activity
    st.on :msg_shutdown               => :evt_shutdown_when_unbound
    st.on :msg_unbind_resp_timeout    => IGNORE
    st.on :msg_reconnect              => IGNORE
    st.on :msg_tell_state             => :evt_tell_state_when_unbound
    st.on :msg_operation_timer        => IGNORE
    st.on :msg_imit_deliver           => :evt_imit_deliver
    st.on :msg_imit_delivery_receipt  => :evt_imit_delivery_receipt
    st.on :msg_imitation_mode         => IGNORE
    st.on :msg_query_state            => :evt_query_state_when_unbound
    st.on :msg_send                   => :evt_send_when_unbound
    st.on :msg_update_gemont_data     => :evt_update_gemont_data

    st.on_enter :on_enter_st_open
  end

  c.state :st_bound_tx do |st|
    st.on :msg_start                  => UNEXPECTED
    st.on :msg_client_connected       => UNEXPECTED
    st.on :msg_client_disconnected    => :evt_client_disconnected
    st.on :msg_connect_fail           => UNEXPECTED
    st.on :msg_raw_package            => :evt_raw_package
    st.on :msg_bind_resp_timeout      => IGNORE
    st.on :msg_check_channel_activity => :evt_check_channel_activity
    st.on :msg_shutdown               => :evt_shutdown_when_bound
    st.on :msg_unbind_resp_timeout    => IGNORE
    st.on :msg_reconnect              => :evt_reconnect
    st.on :msg_tell_state             => :evt_tell_state_when_bound
    st.on :msg_operation_timer        => :evt_operation_timer
    st.on :msg_imit_deliver           => :evt_imit_deliver
    st.on :msg_imit_delivery_receipt  => :evt_imit_delivery_receipt
    st.on :msg_imitation_mode         => :evt_imitation_mode_when_bound
    st.on :msg_query_state            => :evt_query_state_when_bound
    st.on :msg_send                   => :evt_send
    st.on :msg_update_gemont_data     => :evt_update_gemont_data

    st.on_enter :on_enter_st_bound_tx
  end

  c.state :st_bound_rx do |st|
    st.on :msg_start                  => UNEXPECTED
    st.on :msg_client_connected       => UNEXPECTED
    st.on :msg_client_disconnected    => :evt_client_disconnected
    st.on :msg_connect_fail           => UNEXPECTED
    st.on :msg_raw_package            => :evt_raw_package
    st.on :msg_bind_resp_timeout      => IGNORE
    st.on :msg_check_channel_activity => :evt_check_channel_activity
    st.on :msg_shutdown               => :evt_shutdown_when_bound
    st.on :msg_unbind_resp_timeout    => IGNORE
    st.on :msg_reconnect              => :evt_reconnect
    st.on :msg_tell_state             => :evt_tell_state_when_bound
    st.on :msg_operation_timer        => :evt_operation_timer
    st.on :msg_imit_deliver           => :evt_imit_deliver
    st.on :msg_imit_delivery_receipt  => :evt_imit_delivery_receipt
    st.on :msg_imitation_mode         => :evt_imitation_mode_when_bound
    st.on :msg_query_state            => :evt_query_state_when_bound
    st.on :msg_send                   => IGNORE
    st.on :msg_update_gemont_data     => :evt_update_gemont_data

    st.on_enter :on_enter_st_bound_rx
  end

  c.state :st_bound_trx do |st|
    st.on :msg_start                  => UNEXPECTED
    st.on :msg_client_connected       => UNEXPECTED
    st.on :msg_client_disconnected    => :evt_client_disconnected
    st.on :msg_connect_fail           => UNEXPECTED
    st.on :msg_raw_package            => :evt_raw_package
    st.on :msg_bind_resp_timeout      => IGNORE
    st.on :msg_check_channel_activity => :evt_check_channel_activity
    st.on :msg_shutdown               => :evt_shutdown_when_bound
    st.on :msg_unbind_resp_timeout    => IGNORE
    st.on :msg_reconnect              => :evt_reconnect
    st.on :msg_tell_state             => :evt_tell_state_when_bound
    st.on :msg_operation_timer        => :evt_operation_timer
    st.on :msg_imit_deliver           => :evt_imit_deliver
    st.on :msg_imit_delivery_receipt  => :evt_imit_delivery_receipt
    st.on :msg_imitation_mode         => :evt_imitation_mode_when_bound
    st.on :msg_query_state            => :evt_query_state_when_bound
    st.on :msg_send                   => :evt_send
    st.on :msg_update_gemont_data     => :evt_update_gemont_data

    st.on_enter :on_enter_st_bound_trx
  end

  c.start :st_wait_unbind_resp do |st|
    st.on :msg_start                  => UNEXPECTED
    st.on :msg_client_connected       => UNEXPECTED
    st.on :msg_client_disconnected    => :evt_disconnection_when_wait_unbind
    st.on :msg_connect_fail           => UNEXPECTED
    st.on :msg_raw_package            => :evt_raw_package
    st.on :msg_bind_resp_timeout      => :evt_unbind_resp_timeout
    st.on :msg_check_channel_activity => IGNORE
    st.on :msg_shutdown               => IGNORE
    st.on :msg_unbind_resp_timeout    => IGNORE
    st.on :msg_reconnect              => IGNORE
    st.on :msg_tell_state             => :evt_tell_state_when_unbound
    st.on :msg_operation_timer        => IGNORE
    st.on :msg_imit_deliver           => IGNORE
    st.on :msg_imit_delivery_receipt  => IGNORE
    st.on :msg_imitation_mode         => IGNORE
    st.on :msg_query_state            => :evt_query_state_when_unbound
    st.on :msg_send                   => :evt_send_when_unbound
    st.on :msg_update_gemont_data     => :evt_update_gemont_data

    st.on_enter :on_enter_st_wait_unbind_resp
  end

  c.start :st_imitation_mode do |st|
    st.on :msg_start                  => UNEXPECTED
    st.on :msg_client_connected       => UNEXPECTED
    st.on :msg_client_disconnected    => UNEXPECTED
    st.on :msg_connect_fail           => UNEXPECTED
    st.on :msg_raw_package            => UNEXPECTED
    st.on :msg_bind_resp_timeout      => IGNORE
    st.on :msg_check_channel_activity => IGNORE
    st.on :msg_shutdown               => :evt_shutdown_when_unbound
    st.on :msg_unbind_resp_timeout    => IGNORE
    st.on :msg_reconnect              => IGNORE
    st.on :msg_tell_state             => IGNORE
    st.on :msg_operation_timer        => IGNORE
    st.on :msg_imit_deliver           => :evt_imit_deliver
    st.on :msg_imit_delivery_receipt  => :evt_imit_delivery_receipt
    st.on :msg_imitation_mode         => :evt_imitation_mode_when_closed
    st.on :msg_query_state            => IGNORE
    st.on :msg_send                   => :evt_send_when_imitation_mode
    st.on :msg_update_gemont_data     => :evt_update_gemont_data
  end

  c.state :st_shutdown do |st|
    st.on :msg_start                  => UNEXPECTED
    st.on :msg_client_connected       => IGNORE
    st.on :msg_client_disconnected    => IGNORE
    st.on :msg_connect_fail           => IGNORE
    st.on :msg_raw_package            => IGNORE
    st.on :msg_bind_resp_timeout      => IGNORE
    st.on :msg_check_channel_activity => IGNORE
    st.on :msg_shutdown               => IGNORE
    st.on :msg_unbind_resp_timeout    => IGNORE
    st.on :msg_reconnect              => IGNORE
    st.on :msg_tell_state             => IGNORE
    st.on :msg_operation_timer        => IGNORE
    st.on :msg_imit_deliver           => IGNORE
    st.on :msg_imit_delivery_receipt  => IGNORE
    st.on :msg_imitation_mode         => IGNORE
    st.on :msg_query_state            => IGNORE
    st.on :msg_send                   => IGNORE
    st.on :msg_update_gemont_data     => IGNORE
    
    st.on_enter :on_enter_st_shutdown 
  end

end
```

По мнению автора, описание с помощью второго варианта более информативно, чем два других описания, посколько оно позволяет легко определить:

* в каких сообщениях заинтересован агент;
* как каждое из этих сообщений обрабатывается в каждом из состояний.

Но при этом само описание по объему практически равно первоначальному описанию с помощью нотации SObjectizer 4.

# Предварительное заключение

По замыслу, необходимость строго перечисления состояний/сообщений в каждом из событий агента должно играть такую же роль, как контроль pattern matching в функциональных языках программирования со стороны компилятора: компилятор в состоянии указать программисту о том, что не все варианты сопоставления с образцом программист определил. А во время исполнения программы стандартная библиотека порождает исключение, если в pattern matching-выражении ни один из вариантов не сработал. В сумме эти два свойства pattern matching-а положительно сказываются на качестве программы.

Предложенные варианты является лишь первыми шагами в направлении решения проблемы забытых/непредусмотренных событий в состояниях агентов. Возможно, не самыми удачными шагами. Например, не очень понятно, во что выльется подобный подход для больших агентов и для наследования агентов. Тем не менее, он может стать прообразом более удачного решения, которое и будет воплощено в одной из следующих версий SObjectizer.
