=The Template Programs=
The template programs are provided as an example "template" for you to work from when designing new "action mode" screens (these are different than 3270 mode screens).

In your source distribution, under the src subdirectory, you will find the following two COBOL programs related to this demo program:
# template_main.cob
# template_screen.cob
The first (you guessed it) is the "main" program. The second source module is the screen program itself. You should normally divide your applications this way, because more complex applications may require more than one screen. The main program takes care of some basic CobCurses housekeeping, that the individual screens need not be concerned with. This approach is not mandatory, but is recommended for flexibility in future growth. Never-the-less, simple screens //could// be written as a single COBOL source module if you wanted to do so.
==The Main Source Module==
<pre>
        IDENTIFICATION DIVISION.
        PROGRAM-ID. TEMPLATE-MAIN.
        DATA DIVISION.
        WORKING-STORAGE SECTION.
            COPY COBCATTR.
            COPY COBCCOLOUR.
            COPY COBCURSG.
        PROCEDURE DIVISION.
        MAIN-PROGRAM.
            PERFORM NC-OPEN
            CALL "TEMPLATE-SCREEN" USING NC-COBCURSES
            PERFORM NC-CLOSE
            STOP RUN.
        COPY COBCURSP.
        END PROGRAM TEMPLATE-MAIN.
</pre>
The main purpose of this module is simply to invoke the paragraphs NC-OPEN and NC-CLOSE at the correct times. When multiple screens are involved, having the main program simplifies things because the CALLed screens do not need to be concerned with this (calling NC-OPEN multiple times is forbidden).
==The Screen Source Module==
This is the module that will define and drive the screen input and edit process, when called.

'''Note:''' //Please refer to the example code that came in your distribution for important details, since it may be more up-to-date, and include fixes that are not listed here.//

Don't let the apparent complexity bother you, as some of the complexity is due to the advanced "find" feature included in this program, to serve as an example. The advanced find feature allows you to enter the search field, and then use the cursor up and down keys to move through a range of records based upon the current key in the field. A simpler program could be coded by removing paragraphs like 5620-LT-SEARCH, that support the 5600-ACTION-F paragraph.
<pre>
        IDENTIFICATION DIVISION.
        PROGRAM-ID. TEMPLATE-SCREEN.

        ENVIRONMENT DIVISION.
        INPUT-OUTPUT SECTION.
        FILE-CONTROL.

            SELECT DATA-FILE
                ASSIGN TO TEMPLATE-FILE-NAME
                ORGANIZATION IS INDEXED
                ACCESS IS DYNAMIC
                RECORD KEY IS DTA-KEY.

        DATA DIVISION.
        FILE SECTION.

        FD  DATA-FILE.
        01  DATA-RECORD.
            COPY TEMPDATA.
        WORKING-STORAGE SECTION.

            COPY COBCATTR.
            COPY COBCCOLOUR.
            COPY COBCURSL.

            COPY TEMPLATE-WS.

        01  TEMPLATE-FILE-NAME              PIC X(256)
            VALUE "${COBCURSES_DATADIR}/TEMPLATE.X".

        01  RECORD-STATE.
            10  RCD-DEFINED                 PIC X.
                88  NO-RECORD               VALUE 'N'.
                88  DEFINED-RECORD          VALUE 'Y'.
            10  RCD-NEW                     PIC X.
                88  OLD-RECORD              VALUE 'N'.
                88  NEW-RECORD              VALUE 'Y'.
            10  RCD-CHANGES                 PIC X.
                88  NO-CHANGES              VALUE 'N'.
                88  UNSAVED-CHANGES         VALUE 'Y'.

        LINKAGE SECTION.

            COPY COBCURSG.

        PROCEDURE DIVISION USING NC-COBCURSES.

        MAIN-PROGRAM.
            PERFORM 1000-INITIALIZATION.
            PERFORM 5000-PROCESS.
            PERFORM 9000-FINALIZE.
            GOBACK.

        1000-INITIALIZATION.
            PERFORM 1005-PATHNAMES-INIT.
            OPEN I-O DATA-FILE.
            PERFORM 1010-RECORD-INIT.
            PERFORM 1020-COBCURSES-INIT.
            MOVE FNO-ACTION TO NC-FSEQ-STATE.
            EXIT.

        1005-PATHNAMES-INIT.
            MOVE TEMPLATE-FILE-NAME TO NC-PATHNAME.
            PERFORM NC-EDIT-PATHNAME.
            MOVE NC-PATHNAME TO TEMPLATE-FILE-NAME.
            EXIT.

        1010-RECORD-INIT.
            SET NO-RECORD TO TRUE.
            SET OLD-RECORD TO TRUE.
            SET NO-CHANGES TO TRUE.
            EXIT.

        1020-COBCURSES-INIT.
            PERFORM NC-INIT.
            PERFORM NC-CLEAR.
            PERFORM 1030-SCREEN-INIT.
            PERFORM 5100-ACTION-C.
            EXIT.
        1030-SCREEN-INIT.
            COPY TEMPLATE-PD.
            PERFORM 1040-DRAW-SCREEN.
            EXIT.

        1040-DRAW-SCREEN.
            PERFORM NC-DRAW-SCREEN.
            PERFORM NC-DRAW-FIELDS.
            EXIT.

        4000-MOVE-TO-RECORD.
            MOVE FLD-KEY TO DTA-KEY.
            MOVE FLD-DATA TO DTA-DATA.
            MOVE FLD-DESC TO DTA-DESC.
            EXIT.

        4100-MOVE-FROM-RECORD.
            MOVE DTA-KEY TO FLD-KEY.
            MOVE DTA-DATA TO FLD-DATA.
            MOVE DTA-DESC TO FLD-DESC.
            EXIT.

        5000-PROCESS.
            PERFORM NC-FIELD-STATE-MACHINE.
            EXIT.

        5100-ACTION-C.
            PERFORM NC-CLEAR-FIELDS.
            PERFORM NC-RESET-CHANGES.
            PERFORM 1010-RECORD-INIT.
            PERFORM 6100-UPDATE-SCREEN.
            EXIT.

        5200-ACTION-N.
            IF UNSAVED-CHANGES THEN
                PERFORM 8010-WARNING-UNSAVED-CHANGES
            ELSE
                PERFORM 5100-ACTION-C
                MOVE 1 TO NC-FSEQ-NEXT
            END-IF.
            EXIT.

        5300-ACTION-E.
            IF UNSAVED-CHANGES THEN
                PERFORM 8010-WARNING-UNSAVED-CHANGES
            ELSE
                MOVE 9999 TO NC-FSEQ-NEXT
            END-IF.
            EXIT.

        5400-ACTION-S.
            IF DEFINED-RECORD THEN
                IF NEW-RECORD THEN
                    PERFORM 5410-ADD-RECORD
                ELSE
                    PERFORM 5420-UPDATE-RECORD
                END-IF
            ELSE
                MOVE "No record to save." TO NC-MSGBUF
                PERFORM NC-PUT-ERROR-OVERRIDE
            END-IF.
            EXIT.

        5410-ADD-RECORD.
            PERFORM 4000-MOVE-TO-RECORD
            WRITE DATA-RECORD
                INVALID KEY
                    MOVE "Error: Adding a new record."
                        TO NC-MSGBUF
                    PERFORM NC-PUT-ERROR-OVERRIDE
                NOT INVALID KEY
                    SET NO-CHANGES TO TRUE
                    SET OLD-RECORD TO TRUE
                    MOVE "A new record was added (saved)."
                        TO NC-MSGBUF
                    PERFORM NC-PUT-MESSAGE-OVERRIDE
            END-WRITE.
            EXIT.

        5420-UPDATE-RECORD.
            PERFORM 4000-MOVE-TO-RECORD
            REWRITE DATA-RECORD
                INVALID KEY
                    MOVE "Error: Updating the screen record."
                        TO NC-MSGBUF
                    PERFORM NC-PUT-ERROR-OVERRIDE
                NOT INVALID KEY
                    SET NO-CHANGES TO TRUE
                    MOVE "Your record was updated (saved)."
                        TO NC-MSGBUF
                    PERFORM NC-PUT-MESSAGE-OVERRIDE
            END-REWRITE.
            EXIT.

        5500-ACTION-D.
            IF DEFINED-RECORD AND NOT NEW-RECORD THEN
                INITIALIZE DATA-RECORD
                MOVE FLD-KEY TO DTA-KEY
                DELETE DATA-FILE
                    INVALID KEY
                        MOVE "Error: Unable to delete this record."
                            TO NC-MSGBUF
                        PERFORM NC-PUT-ERROR-OVERRIDE
                    NOT INVALID KEY
                        PERFORM 5100-ACTION-C
                        MOVE "The record was deleted." TO NC-MSGBUF
                        PERFORM NC-PUT-MESSAGE-OVERRIDE
                END-DELETE
            ELSE
                STRING "The current record has not been saved, "
                    "and thus cannot be deleted. Do a Clear/Save."
                    INTO NC-MSGBUF
                PERFORM NC-PUT-ERROR-OVERRIDE
            END-IF.
            EXIT.

        5600-ACTION-F.
            IF UNSAVED-CHANGES AND DEFINED-RECORD THEN
                PERFORM 8010-WARNING-UNSAVED-CHANGES
            ELSE
                STRING "Enter search value + CR, or cursor up/down",
                    "to browse." INTO NC-MSGBUF
                PERFORM NC-PUT-MESSAGE-OVERRIDE
                MOVE FSEQ-FIND TO NC-FSEQ-NEXT
                MOVE FNO-KEY TO NC-FSEQ-FIELD-NO(NC-FSEQ-NEXT)
            END-IF.
            EXIT.

        5610-ACTION-F-CONTD.
            PERFORM 1010-RECORD-INIT
            INITIALIZE DATA-RECORD
            MOVE FLD-KEY TO DTA-KEY
            IF NC-FIELD-EXIT-CU THEN
                PERFORM 5620-LT-SEARCH
            END-IF
            IF NC-FIELD-EXIT-CR OR NC-FIELD-EXIT-TAB THEN
                PERFORM 5630-GE-SEARCH
            END-IF
            IF NC-FIELD-EXIT-CD THEN
                PERFORM 5640-GT-SEARCH
            END-IF.
            EXIT.

        5620-LT-SEARCH.
            START DATA-FILE KEY IS < DTA-KEY
                INVALID KEY
                    PERFORM 1010-RECORD-INIT
                NOT INVALID KEY
                    SET DEFINED-RECORD TO TRUE
            END-START
            PERFORM 5650-NEXT-RECORD.
            EXIT.

        5630-GE-SEARCH.
            START DATA-FILE KEY IS >= DTA-KEY
                INVALID KEY
                    PERFORM 1010-RECORD-INIT
                NOT INVALID KEY
                    SET DEFINED-RECORD TO TRUE
            END-START
            PERFORM 5650-NEXT-RECORD.
            EXIT.

        5640-GT-SEARCH.
            START DATA-FILE KEY IS > DTA-KEY
                INVALID KEY
                    PERFORM 1010-RECORD-INIT
                NOT INVALID KEY
                    SET DEFINED-RECORD TO TRUE
            END-START
            PERFORM 5650-NEXT-RECORD.
            EXIT.

        5650-NEXT-RECORD.
            IF DEFINED-RECORD THEN
                READ DATA-FILE NEXT RECORD
                    AT END
                        PERFORM 5100-ACTION-C
                    NOT AT END
                        PERFORM 4100-MOVE-FROM-RECORD
                        SET DEFINED-RECORD TO TRUE
                        SET OLD-RECORD TO TRUE
                        SET NO-CHANGES TO TRUE
                        PERFORM 6100-UPDATE-SCREEN
                END-READ
            ELSE
                PERFORM 5100-ACTION-C
            END-IF.
            EXIT.

        5900-ACTION-EDIT.
            IF DEFINED-RECORD THEN
                IF NC-FIELD-SEARCH > 0
                AND NC-FIELD-SEARCH < FNO-ACTION THEN
                    MOVE FSEQ-EDIT TO NC-FSEQ-NEXT
                    MOVE NC-FIELD-SEARCH
                        TO NC-FSEQ-FIELD-NO(NC-FSEQ-NEXT)
                END-IF
            ELSE
                MOVE "No current record to edit." TO NC-MSGBUF
                PERFORM NC-PUT-ERROR-OVERRIDE
            END-IF.
            EXIT.

        6000-LOOKUP-RECORD.
            MOVE FLD-KEY TO DTA-KEY
            READ DATA-FILE
                INVALID KEY
                    MOVE FLD-KEY TO DTA-KEY
                NOT INVALID KEY
                    PERFORM 4100-MOVE-FROM-RECORD
                    MOVE FNO-ACTION TO NC-FSEQ-NEXT
                    SET DEFINED-RECORD TO TRUE
                    SET OLD-RECORD TO TRUE
                    SET NO-CHANGES TO TRUE
                    PERFORM 6100-UPDATE-SCREEN
            END-READ.
            EXIT.

        6100-UPDATE-SCREEN.
            PERFORM NC-DRAW-FIELDS.
            EXIT.

        7000-ACTION-EVENT.
            IF NC-FIELD-ACTION = 'C' THEN
                PERFORM 5100-ACTION-C
                MOVE SPACES TO FLD-ACTION
            END-IF

            IF NC-FIELD-ACTION = 'N' THEN
                PERFORM 5200-ACTION-N
                MOVE SPACES TO FLD-ACTION
            END-IF

            IF NC-FIELD-ACTION = 'E' THEN
                PERFORM 5300-ACTION-E
                MOVE SPACES TO FLD-ACTION
            END-IF

            IF NC-FIELD-ACTION = 'S' THEN
                PERFORM 5400-ACTION-S
                MOVE SPACES TO FLD-ACTION
            END-IF

            IF NC-FIELD-ACTION = 'D' THEN
                PERFORM 5500-ACTION-D
                MOVE SPACES TO FLD-ACTION
            END-IF

            IF NC-FIELD-ACTION = 'F' THEN
                PERFORM 5600-ACTION-F
                MOVE SPACES TO FLD-ACTION
            END-IF

            IF NC-FIELD-ACTION = SPACES
                PERFORM 5900-ACTION-EDIT
                MOVE SPACES TO FLD-ACTION
            END-IF

            IF FLD-ACTION NOT = SPACES THEN
                PERFORM 8000-ERROR-ACTION
            END-IF.
            EXIT.

        7100-CHANGE-EVENT.
            IF NC-FIELD-NUMBER < FNO-ACTION
            AND NC-FSEQ-STATE NOT = FSEQ-FIND
                SET UNSAVED-CHANGES TO TRUE
            END-IF.
            EXIT.

        7200-VERIFY-EVENT.
            EXIT.

        7500-FIELD-EVENT.
            IF NC-FIELD-NUMBER = FNO-ACTION
                PERFORM 7000-ACTION-EVENT
            END-IF

            IF NC-FSEQ-STATE = FNO-KEY
                PERFORM 6000-LOOKUP-RECORD
            END-IF

            IF NC-FSEQ-STATE = FNO-DESC
                SET DEFINED-RECORD TO TRUE
                SET NEW-RECORD TO TRUE
                SET UNSAVED-CHANGES TO TRUE
            END-IF
            IF NC-FSEQ-STATE = FSEQ-FIND
                PERFORM 5610-ACTION-F-CONTD
                IF NC-FIELD-EXIT-CD OR NC-FIELD-EXIT-CU THEN
                    MOVE FSEQ-FIND TO NC-FSEQ-NEXT
                END-IF
            END-IF.
            EXIT.

        7600-MOUSE-EVENT.
            PERFORM 5900-ACTION-EDIT.
            EXIT.

        8000-ERROR-ACTION.
            SET NC-MSG-TEXT TO ADDRESS OF INF-ACTION
            MOVE LENGTH OF INF-ACTION TO NC-MSG-LENGTH
            PERFORM NC-ERROR-MESSAGE-OVERRIDE.
            EXIT.

        8010-WARNING-UNSAVED-CHANGES.
            MOVE "Warning: You have unsaved changes (Save or Cancel)."
                TO NC-MSGBUF
            PERFORM NC-PUT-ERROR-OVERRIDE.
            EXIT.

        9000-FINALIZE.
            CLOSE DATA-FILE
            PERFORM NC-CLEAR.
            EXIT.

        NC-VERIFY-EVENT.
            PERFORM 7200-VERIFY-EVENT.
            EXIT.

        NC-CHANGE-EVENT.
            PERFORM 7100-CHANGE-EVENT.
            EXIT.

        NC-FIELD-EVENT.
            PERFORM 7500-FIELD-EVENT.
            EXIT.

        NC-MOUSE-EVENT.
            PERFORM 7600-MOUSE-EVENT.
            EXIT.


        COPY COBCURSQ.

        END PROGRAM TEMPLATE-SCREEN.
</pre>
One of the important details in this screen module to observe is the fact that the global area NC-COBCURSES is passed through the LINKAGE SECTION, from the main program to this called screen. All screens must share this global area defined by COPY book COBCURSG. The COPY book COBCURSL is information that should be defined local to a particular screen program.
==COPY Books TEMPLATE-WS & TEMPLATE-PD==
You may be wondering where these copy books came from, if you have yet to build the template program. These COPY books are generated in the src/test subdirectory when the program is made (using make). These are generated by the utility sdgenerate, from the indexed sequential file database that CobCurses maintains.