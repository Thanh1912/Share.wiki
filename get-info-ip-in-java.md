 String remoteHost = request.getRemoteHost();
    String remoteAddr = request.getRemoteAddr();
    if (remoteAddr.equals("0:0:0:0:0:0:0:1")) {
      InetAddress localip = getLocalHost();
      remoteAddr = localip.getHostAddress();
      remoteHost = localip.getHostName();
    }
    int remotePort = request.getRemotePort();

    String msgoutput = remoteHost + " (" + remoteAddr + " : " + remotePort + ")";
    System.out.println(msgoutput);