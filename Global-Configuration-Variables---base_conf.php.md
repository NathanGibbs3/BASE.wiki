# Global Configuration variables. - Set in `base_conf.php`
Variable | Default | Description | Status
-|-|-|-
`$BASE_VERSION` | '1.4.5 (lilias)' | BASE Version / Release Name | DEPRECATED
`$BASE_Language` | 'english' | UI Language - Set to the language you would like people to use while viewing your install of BASE. | [Issue #11](https://github.com/NathanGibbs3/BASE/issues/11)
`$Use_Auth_System` | 0 | Feature Flag - Authentication / Authorization System - Set the `$Use_Auth_System` variable to `1` if you would like to force users to authenticate to use the system.  Only turn this off if the system is not accessible to the public or the network at large.  i.e. a home user testing it out!| Partially Implemented
`$BASE_display_sig_links` | 1 | Feature Flag - UI Display Signature Links. - Set to 0 to remove the links from the display of alerts. | 
`$BASE_urlpath` | '' | Config Setting. - Set the `base_urlpath` to the url location that is the root of your BASE install. **This must be set for BASE to function!** _Do not include a trailing slash!_ Also put the preceding slash. e.g. Your URL is `http://127.0.0.1/base` set this to `/base`
$BASE_installID = '';
$sessionName = str_replace(' ', '_', $BASE_installID . session_name());
$base_custom_footer = '';
$DBlib_path = '';
$DBtype = 'mysql';
$alert_dbname   = 'snort_log';
$alert_host     = 'localhost';
$alert_port     = '';
$alert_user     = 'snort';
$alert_password = 'mypassword';
$archive_exists   = 0; # Set this to 1 if you have an archive DB
$archive_dbname   = 'snort_archive';
$archive_host     = 'localhost';
$archive_port     = '';
$archive_user     = 'snort';
$archive_password = 'mypassword';
$db_connect_method = 1;
$use_referential_integrity = 0;
$action_email_smtp_host = 'smtp.example.com';
$action_email_smtp_localhost = 'localhost';
$action_email_smtp_auth = 1;
$action_email_smtp_user = 'username';
$action_email_smtp_pw = 'password';
$action_email_from = 'smtpuser@example.com';
$action_email_subject = 'BASE Incident Report';
$action_email_msg = '';
$action_email_mode = 0;
$base_style = 'base_style.css';
$chart_bg_color_default     = array(255,255,255);
$chart_lgrid_color_default  = array(205,205,205);
$chart_bar_color_default    = array(190, 5, 5);
$MAX_ROWS = 10;
$show_rows = 48;
$last_num_alerts = 15;
$last_num_ualerts = 15;
$last_num_uports = 15;
$last_num_uaddr = 15;
$freq_num_alerts = 5;
$freq_num_uaddr = 15;
$freq_num_uports = 15;
$max_scroll_buttons = 12;
$debug_mode = 0;
$debug_time_mode = 1;
$html_no_cache = 1;
$sql_trace_mode = 0;
$sql_trace_file = '';
$refresh_stat_page = 1;
$refresh_all_pages = 0;
$stat_page_refresh_time = 180;
$show_previous_alert = 0;
$max_script_runtime = 180;
$ip_address_input = 2;
$use_sig_list = 0;
$resolve_IP = 0;
$show_expanded_query = 0;     
$show_summary_stats = 0;
$dns_cache_lifetime = 20160;
$whois_cache_lifetime = 40320;
$portscan_file = '';
$portscan_payload_in_signature = '1';
$event_cache_auto_update = 1;
$maintain_history = 1;
$main_page_detail = 1;
$avoid_counts = 0;
$show_first_last_links = 0;
$external_whois_link = 'http://www.dnsstuff.com/tools/whois.ch?ip=';
$arin_ip  = "199.212.0.46";
$apnic_ip = "23.239.6.76";
$ripe_ip  = "193.0.6.135";
$jnic_ip  = "192.41.192.40";
$afrinic_ip = "196.216.2.21";
$lacnic_ip = "200.3.14.10";
$external_dns_link = 'http://www.dnsstuff.com/tools/ptr.ch?ip=';
$external_all_link = 'http://www.whois.sc/';
$external_port_link = array(
$external_sig_link = array('bugtraq'   => array('http://www.securityfocus.com/bid/', ''),
$use_user_session = 0;
$user_session_path = '';
$user_session_function = '';
$colored_alerts = 0;
$priority_colors = array ('FF0000','FFFF00','FF9900','999999','FFFFFF','006600');
$graph_font_name = "DejaVuSans";
$BASE_path = dirname(__FILE__);
