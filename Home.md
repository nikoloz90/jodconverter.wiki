` SigarProcessManager sigarProcessManager = new SigarProcessManager();
        officeManager = new DefaultOfficeManagerConfiguration()
                .setConnectionProtocol(OfficeConnectionProtocol.SOCKET)
                .setOfficeHome(officeHome)
                .setPortNumbers(portNumbers)
                .setProcessManager(sigarProcessManager)
                .setWorkDir(new File(officeWorkDir))
                .setTemplateProfileDir(new File(officeTemplateDir))
                .buildOfficeManager();`