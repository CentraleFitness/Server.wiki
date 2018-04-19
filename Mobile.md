Mobile api routes

        STATUS("code"),
        APIKEY("apiKey"),
        UUID("UUID"),
        COMMAND("commande"),
        MODULEIDS("moduleIDS"),
        SESSION_ID("moduleID"),
        COMMAND_NAME("cmd"),
        COMMAND_PARAMS("params"),
        PRODUCTION("production"),
        ;
        public String key;
        Field(String key) {
            this.key = key;
        }
    }

    public enum Command {
        SET_MODULE_ID("setModuleId"),
        ;
        public String key;
        Command(String key) {
            this.key = key;
        }
    }

    public enum Status {
        GENERIC_OK("001", "ok"),
        GENERIC_KO("401", "ko"),
        INTERNAL_SERVER_ERROR("666", "Internal server error"),
