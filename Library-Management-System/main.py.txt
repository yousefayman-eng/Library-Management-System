# ==========================================
# SECTION 1: IMPORTS 
# Purpose: Import  libraries, and initialize Oracle  client.
# ==========================================
import customtkinter as ctk 
import ctypes 
from tkinter import filedialog, messagebox 
from PIL import Image 
import oracledb 
import os 
import sys 
import shutil 
from tkcalendar import Calendar 

IMG_DIR = "book_covers"
if not os.path.exists(IMG_DIR):
    os.makedirs(IMG_DIR)

lib_path = r"C:\oraclexe\instantclient_19_30"

try: 
    if os.path.exists(lib_path): 
        oracledb.init_oracle_client(lib_dir=lib_path) 
        print("✅ Oracle Thick Mode Activated Successfully!") 
    else: 
        print(f"❌ Error: Path not found at {lib_path}") 
except Exception as e: 
    print(f"❌ Oracle Initialization Error: {e}") 

ctk.set_appearance_mode("Light") 
ctk.set_default_color_theme("blue") 

# ==========================================
# SECTION 2: MAIN APPLICATION CLASS
# ==========================================
class ModernLibraryApp(ctk.CTk): 
    def __init__(self): 
        super().__init__() 

        self.title("MNU Library Management System")
        self.geometry("1300x850")
        
        self.sidebar_color = "#0B0A26"
        self.main_bg_color = "#AFBDD4"
        self.card_color = "#F8F9FA"
        self.accent_blue = "#3533CD"
        
        self.configure(fg_color=self.sidebar_color) 

        self.overrideredirect(True) 
        self.is_maximized = False 

        def apply_window_taskbar_fix(): 
            try: 
                hwnd = ctypes.windll.user32.GetParent(self.winfo_id())
                style = ctypes.windll.user32.GetWindowLongW(hwnd, -20)
                style = style & ~0x00000080
                style = style | 0x00040000
                ctypes.windll.user32.SetWindowLongW(hwnd, -20, style) 
                
                style2 = ctypes.windll.user32.GetWindowLongW(hwnd, -16)
                style2 = style2 | 0x00080000
                style2 = style2 | 0x00020000
                ctypes.windll.user32.SetWindowLongW(hwnd, -16, style2) 
                
                self.withdraw() 
                self.deiconify() 
            except: 
                pass 
 
        self.after(10, apply_window_taskbar_fix)

        self.book_image_path = None 

        self.sidebar_frame = ctk.CTkFrame(self, fg_color=self.sidebar_color, corner_radius=0, width=260) 
        self.sidebar_frame.pack(side="left", fill="y")
        self.sidebar_frame.pack_propagate(False) 

        self.logo_label = ctk.CTkLabel(self.sidebar_frame, text="📖 LibraryMS", font=ctk.CTkFont(size=24, weight="bold"), text_color="white", justify="left")
        self.logo_label.pack(pady=(40, 30), padx=25, anchor="w") 

        self.btn_add_new = ctk.CTkButton(self.sidebar_frame, text="+ Add New Book", fg_color=self.accent_blue, hover_color="#2A29A3", font=ctk.CTkFont(weight="bold"), height=42, command=lambda: self.navigate_to_page("books_form"))
        self.btn_add_new.pack(pady=(0, 35), padx=20, fill="x") 

        self.nav_buttons = {} 
        nav_items = [ 
            ("🏠 Dashboard", "dashboard"), 
            ("📚 Books & Copies", "books"), 
            ("✍️ Authors", "authors"), 
            ("👥 Customers", "customers"),
            ("👔 Staff Management", "staff"), 
            ("📅 Events", "events"), 
            ("⭐ Recommendations", "recommendations"), 
            ("⚙️ Settings", "settings"), 
        ] 

        for text, page_key in nav_items: 
            is_active = page_key == "dashboard" 
            bg = self.accent_blue if is_active else "transparent"
            btn = ctk.CTkButton( 
                self.sidebar_frame, text=text, fg_color=bg, hover_color=self.accent_blue, 
                text_color="white" if is_active else "#A5A6D8", font=ctk.CTkFont(size=15), 
                anchor="w", height=45, corner_radius=10, 
                command=lambda k=page_key: self.navigate_to_page(k)
            ) 
            btn.pack(pady=4, padx=15, fill="x") 
            self.nav_buttons[page_key] = btn 

        self.main_frame = ctk.CTkFrame(self, fg_color=self.main_bg_color, corner_radius=35)
        self.main_frame.pack(side="right", fill="both", expand=True, padx=(0, 15), pady=15) 

        self.top_bar = ctk.CTkFrame(self.main_frame, fg_color="transparent", height=50) 
        self.top_bar.pack(fill="x", padx=40, pady=(20, 5)) 

        def toggle_maximize(): 
            if self.is_maximized: 
                self.geometry("1300x850") 
                self.btn_maximize.configure(text="□") 
                self.is_maximized = False
                self.main_frame.pack_configure(padx=(0, 15), pady=15) 
            else: 
                w, h = self.winfo_screenwidth(), self.winfo_screenheight() 
                self.geometry(f"{w}x{h}+0+0") 
                self.btn_maximize.configure(text="❐") 
                self.is_maximized = True
                self.main_frame.pack_configure(padx=0, pady=0) 

        def minimize_window(): 
            try: ctypes.windll.user32.ShowWindow(ctypes.windll.user32.GetParent(self.winfo_id()), 6) 
            except: pass 

        ctk.CTkButton(self.top_bar, text="✕", width=45, height=35, fg_color="transparent", hover_color="#E81123", text_color="black", command=self.destroy).pack(side="right") 
        self.btn_maximize = ctk.CTkButton(self.top_bar, text="□", width=45, height=35, fg_color="transparent", hover_color="#D1D9E6", text_color="black", command=toggle_maximize) 
        self.btn_maximize.pack(side="right") 
        ctk.CTkButton(self.top_bar, text="—", width=45, height=35, fg_color="transparent", hover_color="#D1D9E6", text_color="black", command=minimize_window).pack(side="right")

        self.content_area = ctk.CTkFrame(self.main_frame, fg_color="transparent") 
        self.content_area.pack(fill="both", expand=True) 

        self._drag_x = self._drag_y = None 
        def start_move(e): self._drag_x, self._drag_y = e.x, e.y 
        def do_move(e): 
            if not self.is_maximized: self.geometry(f"+{self.winfo_x()+(e.x-self._drag_x)}+{self.winfo_y()+(e.y-self._drag_y)}")
        self.top_bar.bind("<ButtonPress-1>", start_move) 
        self.top_bar.bind("<B1-Motion>", do_move) 

        self.current_page = None 
        self.navigate_to_page("dashboard") 

    # ==========================================
    # SECTION 3: DATABASE OPERATIONS (SQL)
    # Purpose:  functions for connecting, updating, deleting, and managing DB .
    # ==========================================
    def establish_db_connection(self): 
        try: 
            return oracledb.connect(user="LIBRARY", password="sys", dsn="localhost:1521/XE") 
        except oracledb.Error as e: 
            messagebox.showerror("Connection Error", f"Failed to connect to Database.\nReason: {e}")
            return None 

    def delete_database_record(self, table_name, pk_col, pk_val, page_key):
        conn = self.establish_db_connection()
        if not conn:
            return

        try:
            cur = conn.cursor()
            impact_lines = []

            if table_name == "AUTHOR":
                cur.execute("SELECT COUNT(*) FROM BOOK WHERE AUTHOR_ID = :1", [pk_val])
                book_count = cur.fetchone()[0]
                if book_count > 0:
                    cur.execute("SELECT COUNT(*) FROM COPY c JOIN BOOK b ON c.ISBN = b.ISBN WHERE b.AUTHOR_ID = :1", [pk_val])
                    copy_count = cur.fetchone()[0]
                    cur.execute("SELECT COUNT(*) FROM RECOMMENDS r JOIN BOOK b ON r.ISBN = b.ISBN WHERE b.AUTHOR_ID = :1", [pk_val])
                    rec_count = cur.fetchone()[0]
                    cur.execute("SELECT COUNT(*) FROM EVENT WHERE AUTHOR_ID = :1", [pk_val])
                    event_count = cur.fetchone()[0]
                    impact_lines.append(f"• {book_count} Book(s) written by this author")
                    if copy_count:
                        impact_lines.append(f"• {copy_count} Physical Copy(ies) of those books")
                    if rec_count:
                        impact_lines.append(f"• {rec_count} Staff Recommendation(s) for those books")
                    if event_count:
                        impact_lines.append(f"• {event_count} Event(s) hosted by this author")

            elif table_name == "BOOK":
                cur.execute("SELECT COUNT(*) FROM COPY WHERE ISBN = :1", [pk_val])
                copy_count = cur.fetchone()[0]
                cur.execute("SELECT COUNT(*) FROM RECOMMENDS WHERE ISBN = :1", [pk_val])
                rec_count = cur.fetchone()[0]
                if copy_count:
                    impact_lines.append(f"• {copy_count} Physical Copy(ies) of this book")
                if rec_count:
                    impact_lines.append(f"• {rec_count} Staff Recommendation(s) for this book")

            elif table_name == "CUSTOMER":
                cur.execute("SELECT COUNT(*) FROM COPY WHERE CUSTOMER_ID = :1", [pk_val])
                purch_count = cur.fetchone()[0]
                if purch_count:
                    impact_lines.append(f"• {purch_count} Purchase record(s) linked to this customer\n  (copies will be returned to stock automatically)")

            elif table_name == "STAFF":
                cur.execute("SELECT COUNT(*) FROM RECOMMENDS WHERE SSN = :1", [pk_val])
                rec_count = cur.fetchone()[0]
                if rec_count:
                    impact_lines.append(f"• {rec_count} Recommendation(s) written by this staff member")

        except Exception as e:
            messagebox.showerror("Error", f"Could not check dependencies.\nReason: {e}")
            conn.close()
            return

        if impact_lines:
            impact_text = "\n".join(impact_lines)
            confirm_msg = (
                f"⚠️  WARNING — Cascading Delete\n\n"
                f"Deleting this record will also permanently remove:\n\n"
                f"{impact_text}\n\n"
                f"Are you absolutely sure you want to delete this\n"
                f"record and everything linked to it?"
            )
        else:
            confirm_msg = (
                f"Are you sure you want to delete record '{pk_val}'?\n\n"
                f"This action cannot be undone."
            )

        if not messagebox.askyesno("Confirm Delete", confirm_msg):
            conn.close()
            return

        try:
            cur = conn.cursor()

            if table_name == "AUTHOR":
                cur.execute("UPDATE COPY SET CUSTOMER_ID = NULL, PURCHASE_DATE = NULL WHERE ISBN IN (SELECT ISBN FROM BOOK WHERE AUTHOR_ID = :1)", [pk_val])
                cur.execute("DELETE FROM COPY WHERE ISBN IN (SELECT ISBN FROM BOOK WHERE AUTHOR_ID = :1)", [pk_val])
                cur.execute("DELETE FROM RECOMMENDS WHERE ISBN IN (SELECT ISBN FROM BOOK WHERE AUTHOR_ID = :1)", [pk_val])
                cur.execute("DELETE FROM EVENT WHERE AUTHOR_ID = :1", [pk_val])
                cur.execute("DELETE FROM BOOK WHERE AUTHOR_ID = :1", [pk_val])
                cur.execute("DELETE FROM AUTHOR WHERE AUTHOR_ID = :1", [pk_val])

            elif table_name == "BOOK":
                cur.execute("DELETE FROM COPY WHERE ISBN = :1", [pk_val])
                cur.execute("DELETE FROM RECOMMENDS WHERE ISBN = :1", [pk_val])
                cur.execute("DELETE FROM BOOK WHERE ISBN = :1", [pk_val])

            elif table_name == "CUSTOMER":
                cur.execute("UPDATE COPY SET CUSTOMER_ID = NULL, PURCHASE_DATE = NULL WHERE CUSTOMER_ID = :1", [pk_val])
                cur.execute("DELETE FROM CUSTOMER WHERE CUSTOMER_ID = :1", [pk_val])

            elif table_name == "STAFF":
                cur.execute("DELETE FROM RECOMMENDS WHERE SSN = :1", [pk_val])
                cur.execute("DELETE FROM STAFF WHERE SSN = :1", [pk_val])

            elif table_name == "EVENT":
                cur.execute("DELETE FROM EVENT WHERE EVENT_ID = :1", [pk_val])

            elif table_name == "RECOMMENDS":
                cur.execute(f"DELETE FROM RECOMMENDS WHERE {pk_col} = :1", [pk_val])

            else:
                cur.execute(f"DELETE FROM {table_name} WHERE {pk_col} = :1", [pk_val])

            conn.commit()
            self.display_success_notification(self.content_area, "Deleted successfully!")
            self.navigate_to_page(page_key)

        except Exception as e:
            messagebox.showerror("Delete Error", f"Could not delete.\nReason: {e}")
        finally:
            conn.close()

    def update_database_record(self, table, pk_col, old_pk, new_values, headers, page_key, image_path=None):
        conn = self.establish_db_connection()
        if not conn:
            return
        try:
            cur = conn.cursor()

            def v(header_name):
                if header_name in headers:
                    return new_values[headers.index(header_name)]
                return None

            if table == "BOOK":
                new_isbn = v("ISBN")
                if new_isbn and new_isbn != old_pk:
                    cur.execute("UPDATE COPY SET ISBN = :1 WHERE ISBN = :2", [new_isbn, old_pk])
                    old_img = os.path.join(IMG_DIR, f"{old_pk}.png")
                    new_img = os.path.join(IMG_DIR, f"{new_isbn}.png")
                    if os.path.exists(old_img):
                        os.rename(old_img, new_img)
                if image_path:
                    dest_isbn = new_isbn if new_isbn else old_pk
                    shutil.copy(image_path, os.path.join(IMG_DIR, f"{dest_isbn}.png"))
                cur.execute("UPDATE BOOK SET ISBN = :1, TITLE = :2, GENRE = :3, PRICE = :4 WHERE ISBN = :5", [v("ISBN"), v("Title"), v("Genre"), v("Price"), old_pk])

            elif table == "AUTHOR":
                cur.execute("UPDATE AUTHOR SET AUTHOR_ID = :1, F_NAME = :2, L_NAME = :3, E_MAIL = :4, BIO = :5 WHERE AUTHOR_ID = :6", [v("Author ID"), v("First Name"), v("Last Name"), v("E-Mail"), v("Bio"), old_pk])

            elif table == "CUSTOMER":
                cur.execute("UPDATE CUSTOMER SET CUSTOMER_ID = :1, F_NAME = :2, L_NAME = :3, E_MAIL = :4 WHERE CUSTOMER_ID = :5", [v("Customer ID"), v("First Name"), v("Last Name"), v("E-Mail"), old_pk])

            elif table == "STAFF":
                cur.execute("UPDATE STAFF SET SSN = :1, F_NAME = :2, L_NAME = :3, ROLE = :4 WHERE SSN = :5", [v("SSN"), v("First Name"), v("Last Name"), v("Role"), old_pk])

            elif table == "EVENT":
                cur.execute("UPDATE EVENT SET EVENT_ID = :1, NAME = :2, EVENT_DATE = TO_DATE(:3, 'YYYY-MM-DD'), AUTHOR_ID = :4 WHERE EVENT_ID = :5", [v("Event ID"), v("Name"), v("Date"), v("Author ID"), old_pk])

            elif table == "COPY":
                cur.execute("UPDATE COPY SET COPY_NO = :1, ISBN = :2, CONDITION = :3, IS_SIGNED = :4, CUSTOMER_ID = :5, PURCHASE_DATE = TO_DATE(:6, 'YYYY-MM-DD') WHERE COPY_NO = :7", [v("Copy No"), v("ISBN"), v("Condition"), v("Signed"), v("Customer ID"), v("Purchase Date"), old_pk])

            elif table == "RECOMMENDS":
                cur.execute("UPDATE RECOMMENDS SET SSN = :1, ISBN = :2, REVIEW = :3 WHERE ISBN = :4", [v("Staff SSN"), v("ISBN"), v("Review"), old_pk])

            else:
                messagebox.showerror("Update Error", f"Unknown table: {table}")
                return

            conn.commit()
            self.display_success_notification(self.content_area, "Updated Successfully!")
            self.navigate_to_page(page_key)

        except Exception as e:
            messagebox.showerror("Update Error", str(e))
        finally:
            conn.close()

    def return_book_copy_to_stock(self, pk_col, pk_val, page_key):
        if messagebox.askyesno("Return to Stock", f"Return copy '{pk_val}' to stock?\nThis will clear the Customer ID and Purchase Date."):
            conn = self.establish_db_connection()
            if conn:
                try:
                    cur = conn.cursor()
                    cur.execute(f"UPDATE COPY SET CUSTOMER_ID = NULL, PURCHASE_DATE = NULL WHERE {pk_col} = :1", [pk_val])
                    conn.commit()
                    self.display_success_notification(self.content_area, f"Copy '{pk_val}' returned to stock successfully!")
                    self.navigate_to_page(page_key)
                except Exception as e:
                    messagebox.showerror("Error", f"Could not return copy to stock.\nReason: {e}")
                finally:
                    conn.close()

    # ==========================================
    # SECTION 4:  HELPER FUNCTIONS
    # Purpose: Image , popups, success notifications, and side-bar .
    # ==========================================
    def open_calendar_selector(self, entry_widget):
        top = ctk.CTkToplevel(self)
        top.title("Select Date")
        top.geometry("350x420")
        top.configure(fg_color="white")
        top.attributes("-topmost", True)
        top.grab_set() 
        
        cal = Calendar(top, selectmode='day', date_pattern='yyyy-mm-dd',
                       background=self.accent_blue, foreground='white',
                       selectbackground=self.sidebar_color, normalbackground=self.card_color,
                       headersbackground=self.accent_blue, headersforeground='white',
                       weekendbackground=self.card_color, weekendforeground=self.accent_blue)
        cal.pack(pady=20, padx=20, fill="both", expand=True)
        
        def set_date():
            entry_widget.delete(0, 'end')
            entry_widget.insert(0, cal.get_date())
            top.destroy()
            
        ctk.CTkButton(top, text="Confirm Selection", command=set_date, fg_color=self.accent_blue, hover_color="#2A29A3", corner_radius=12, height=40, font=ctk.CTkFont(weight="bold")).pack(pady=(0, 20), padx=20, fill="x")

    def prompt_image_selection(self, btn): 
        file_path = filedialog.askopenfilename(filetypes=[("Image Files", "*.png *.jpg *.jpeg *.bmp")]) 
        if file_path: 
            self.book_image_path = file_path 
            btn.configure(text="✔️ Image Selected", fg_color="#10B981")
            return file_path
        return None

    def display_success_notification(self, parent, msg="Saved successfully!"): 
        bar = ctk.CTkFrame(parent, fg_color="#10B981", corner_radius=10, height=45) 
        bar.pack(fill="x", padx=40, pady=(0, 10)) 
        ctk.CTkLabel(bar, text=f"✅  {msg}", text_color="white", font=ctk.CTkFont(size=14, weight="bold")).pack(pady=10)
        bar.after(2500, bar.destroy) 

    def update_sidebar_active_state(self, active_key): 
        for key, btn in self.nav_buttons.items(): 
            if key == active_key: 
                btn.configure(fg_color=self.accent_blue, text_color="white") 
            else: 
                btn.configure(fg_color="transparent", text_color="#A5A6D8")

    def navigate_to_page(self, page_key): 
        for widget in self.content_area.winfo_children(): 
            widget.destroy() 
        self.update_sidebar_active_state(page_key) 
        pages = { 
            "dashboard": self.render_dashboard_page, 
            "books": self.render_books_page, 
            "books_form": self.render_add_book_form,
            "authors": self.render_authors_page, 
            "customers": self.render_customers_page, 
            "staff": self.render_staff_page, 
            "events": self.render_events_page, 
            "recommendations": self.render_recommendations_page, 
            "settings": self.render_settings_page, 
        } 
        if page_key in pages:
            pages[page_key]() 

    # ==========================================
    # SECTION 5: UI COMPONENT
    #  Reusable functions to build  inputs, buttons, tables, and headers.
    # ==========================================
    def create_form_input(self, parent, label, placeholder="", row=0, col=0): 
        frame = ctk.CTkFrame(parent, fg_color="transparent") 
        frame.grid(row=row, column=col, padx=15, pady=8, sticky="ew") 
        ctk.CTkLabel(frame, text=label, font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(anchor="w") 
        entry = ctk.CTkEntry(frame, placeholder_text=placeholder, height=42, corner_radius=10, fg_color="white", border_color="#D1D5DB", border_width=1, font=ctk.CTkFont(size=13)) 
        entry.pack(fill="x", pady=(4, 0)) 
        return entry 

    def create_dropdown_menu(self, parent, label, values, row=0, col=0): 
        frame = ctk.CTkFrame(parent, fg_color="transparent") 
        frame.grid(row=row, column=col, padx=15, pady=8, sticky="ew")
        ctk.CTkLabel(frame, text=label, font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(anchor="w") 
        combo = ctk.CTkOptionMenu(frame, values=values, height=42, corner_radius=10, fg_color="white", button_color=self.accent_blue, text_color="#374151", font=ctk.CTkFont(size=13)) 
        combo.pack(fill="x", pady=(4, 0))
        return combo 

    def create_save_button(self, parent, text="💾 Save", command=None): 
        ctk.CTkButton(parent, text=text, fg_color=self.accent_blue, hover_color="#2A29A3", font=ctk.CTkFont(size=15, weight="bold"), height=45, corner_radius=12, command=command).pack(side="left", padx=8) 

    def create_cancel_button(self, parent, command=None): 
        ctk.CTkButton(parent, text="✕ Cancel", fg_color="#6B7280", hover_color="#4B5563", font=ctk.CTkFont(size=15, weight="bold"), height=45, corner_radius=12, command=command).pack(side="left", padx=8) 

    def create_search_bar_widget(self, parent, placeholder, command): 
        search_frame = ctk.CTkFrame(parent, fg_color="transparent") 
        search_frame.pack(fill="x", padx=40, pady=(10, 10)) 
        search_entry = ctk.CTkEntry(search_frame, placeholder_text=placeholder, width=400, height=40) 
        search_entry.pack(side="left", padx=(0, 10)) 
        ctk.CTkButton(search_frame, text="🔍 Search", width=100, height=40, command=lambda: command(search_entry.get())).pack(side="left")

    def create_section_header(self, parent, text, export_data=None): 
        frame = ctk.CTkFrame(parent, fg_color="transparent")
        frame.pack(fill="x", pady=(10, 5))
        ctk.CTkLabel(frame, text=text, font=ctk.CTkFont(size=16, weight="bold"), text_color="#374151").pack(side="left")
        
        if export_data:
            headers, rows, title = export_data
            def open_export():
                self.open_export_dialog(title, headers, rows)
            ctk.CTkButton(frame, text="📥 Export", width=70, height=28, fg_color="#10B981", hover_color="#059669", font=ctk.CTkFont(weight="bold"), command=open_export).pack(side="right")

    def render_data_table(self, parent, headers, rows, table_name=None, pk_col=None, pk_idx=None, page_key=None):
        table_frame = ctk.CTkFrame(parent, fg_color=self.card_color, corner_radius=20) 
        table_frame.pack(fill="both", expand=True) 
        display_headers = headers + ["Actions"] 
        num_cols = len(display_headers)
        header_row = ctk.CTkFrame(table_frame, fg_color=self.accent_blue, corner_radius=12) 
        header_row.pack(fill="x", padx=15, pady=(15, 5)) 

        for i in range(num_cols): header_row.columnconfigure(i, weight=1, uniform="col_group") 
        for i, h in enumerate(display_headers): 
            ctk.CTkLabel(header_row, text=h, font=ctk.CTkFont(size=13, weight="bold"), text_color="white", anchor="center").grid(row=0, column=i, padx=5, pady=10, sticky="nsew")

        for i, row in enumerate(rows): 
            bg = "white" if i % 2 == 0 else "#F1F5F9" 
            row_frame = ctk.CTkFrame(table_frame, fg_color=bg, corner_radius=8) 
            row_frame.pack(fill="x", padx=15, pady=2) 
            for j in range(num_cols): row_frame.columnconfigure(j, weight=1, uniform="col_group")
            
            labels = []
            for j, cell in enumerate(row): 
                lbl = ctk.CTkLabel(row_frame, text=str(cell) if cell is not None else "-", font=ctk.CTkFont(size=13), text_color="#374151", anchor="center")
                lbl.grid(row=0, column=j, padx=5, pady=8, sticky="nsew") 
                labels.append(lbl)
            
            btns_container = ctk.CTkFrame(row_frame, fg_color="transparent") 
            btns_container.grid(row=0, column=num_cols-1, sticky="nsew")
            btns_container.columnconfigure(0, weight=1)
            btns_container.rowconfigure(0, weight=1)
            pk_val = row[pk_idx] if pk_idx is not None and len(row) > pk_idx else None

            inner_btns = ctk.CTkFrame(btns_container, fg_color="transparent")
            inner_btns.grid(row=0, column=0, sticky="")

            def start_edit(r_frame=row_frame, r_labels=labels, r_data=row, p_val=pk_val, container=inner_btns):
                for lbl in r_labels: lbl.grid_forget()
                for widget in container.winfo_children(): widget.destroy()
                self.book_image_path = None
                entries = []
                for idx, val in enumerate(r_data):
                    entry = ctk.CTkEntry(r_frame, font=ctk.CTkFont(size=12), height=28, justify="center")
                    entry.insert(0, str(val) if val is not None else "")
                    entry.grid(row=0, column=idx, padx=2, pady=5, sticky="ew")
                    if "DATE" in headers[idx].upper():
                        ctk.CTkButton(r_frame, text="🗓️", width=25, height=25, command=lambda e=entry: self.open_calendar_selector(e)).grid(row=0, column=idx, sticky="e", padx=5)
                    if headers[idx] == "Copies Count": entry.configure(state="disabled")
                    entries.append(entry)
                
                def save_changes():
                    self.update_database_record(table_name, pk_col, p_val, [e.get() for e in entries], headers, page_key, self.book_image_path)

                if table_name == "BOOK":
                    ctk.CTkButton(container, text="🖼️", width=30, height=30, fg_color="#64748B", command=lambda: self.prompt_image_selection(ctk.CTkButton)).pack(side="left", padx=2)

                ctk.CTkButton(container, text="✔️", width=30, height=30, fg_color="#10B981", command=save_changes).pack(side="left", padx=2)
                ctk.CTkButton(container, text="✕", width=30, height=30, fg_color="#6B7280", command=lambda: self.navigate_to_page(page_key)).pack(side="left", padx=2)

            ctk.CTkButton(inner_btns, text="📝", width=30, height=30, fg_color="#3B82F6", command=start_edit).pack(side="left", padx=2)

            if table_name == "BOOK":
                def trigger_add_copy(r_isbn=pk_val):
                    self.open_add_copy_dialog(r_isbn)
                ctk.CTkButton(inner_btns, text="➕", width=30, height=30, fg_color="#8B5CF6", command=trigger_add_copy).pack(side="left", padx=2)

            is_sold_copies_table = (table_name == "COPY" and "Customer ID" in headers)

            if is_sold_copies_table:
                ctk.CTkButton(
                    inner_btns, text="↩️", width=30, height=30, fg_color="#F59E0B", hover_color="#D97706",
                    command=lambda c=pk_col, v=pk_val, k=page_key: self.return_book_copy_to_stock(c, v, k)
                ).pack(side="left", padx=2)
            else:
                ctk.CTkButton(
                    inner_btns, text="🗑️", width=30, height=30, fg_color="#EF4444",
                    command=lambda t=table_name, c=pk_col, v=pk_val, k=page_key: self.delete_database_record(t, c, v, k)
                ).pack(side="left", padx=2)

    def render_available_copies_table(self, parent, headers, rows):
        table_frame = ctk.CTkFrame(parent, fg_color=self.card_color, corner_radius=20)
        table_frame.pack(fill="both", expand=True)
        display_headers = headers + ["Actions"]
        num_cols = len(display_headers)
        header_row = ctk.CTkFrame(table_frame, fg_color=self.accent_blue, corner_radius=12)
        header_row.pack(fill="x", padx=15, pady=(15, 5))
        for i in range(num_cols):
            header_row.columnconfigure(i, weight=1, uniform="col_group")
        for i, h in enumerate(display_headers):
            ctk.CTkLabel(header_row, text=h, font=ctk.CTkFont(size=13, weight="bold"), text_color="white", anchor="center").grid(row=0, column=i, padx=5, pady=10, sticky="nsew")

        for i, row in enumerate(rows):
            bg = "white" if i % 2 == 0 else "#F1F5F9"
            row_frame = ctk.CTkFrame(table_frame, fg_color=bg, corner_radius=8)
            row_frame.pack(fill="x", padx=15, pady=2)
            for j in range(num_cols):
                row_frame.columnconfigure(j, weight=1, uniform="col_group")

            for j, cell in enumerate(row):
                ctk.CTkLabel(row_frame, text=str(cell) if cell is not None else "-", font=ctk.CTkFont(size=13), text_color="#374151", anchor="center").grid(row=0, column=j, padx=5, pady=8, sticky="nsew")

            copy_no_val = row[0]

            btns_container = ctk.CTkFrame(row_frame, fg_color="transparent")
            btns_container.grid(row=0, column=num_cols - 1, sticky="nsew")
            btns_container.columnconfigure(0, weight=1)
            btns_container.rowconfigure(0, weight=1)
            inner_sell = ctk.CTkFrame(btns_container, fg_color="transparent")
            inner_sell.grid(row=0, column=0, sticky="")

            def trigger_sell_dialog(copy_no=copy_no_val):
                self.open_sell_copy_dialog(copy_no)

            ctk.CTkButton(inner_sell, text="Sell 💰", width=70, height=30, fg_color="#10B981", hover_color="#059669", font=ctk.CTkFont(size=12, weight="bold"), command=trigger_sell_dialog).pack(side="left", padx=4)

    # ==========================================
    # SECTION 6: EXPORT FUNCTIONS
    # generating Excel and PDF reports 
    # ==========================================
    def open_export_dialog(self, title, headers, data):
        dialog = ctk.CTkToplevel(self)
        dialog.title("Export Options")
        dialog.geometry("300x200")
        dialog.configure(fg_color="white")
        dialog.attributes("-topmost", True)
        dialog.grab_set()

        ctk.CTkLabel(dialog, text=f"Export: {title.replace('_', ' ')}", font=ctk.CTkFont(size=16, weight="bold"), text_color=self.accent_blue).pack(pady=(20, 20))

        def to_excel():
            dialog.destroy()
            self.export_data_to_excel(title, headers, data)
             
        def to_pdf():
            dialog.destroy()
            self.export_data_to_pdf(title, headers, data)

        ctk.CTkButton(dialog, text="📊 Export to Excel", fg_color="#107C41", hover_color="#185C37", height=40, font=ctk.CTkFont(weight="bold"), command=to_excel).pack(fill="x", padx=40, pady=5)
        ctk.CTkButton(dialog, text="📄 Export to PDF", fg_color="#E3242B", hover_color="#B31B21", height=40, font=ctk.CTkFont(weight="bold"), command=to_pdf).pack(fill="x", padx=40, pady=5)

    def export_data_to_excel(self, title, headers, data):
        file_path = filedialog.asksaveasfilename(defaultextension=".xlsx", filetypes=[("Excel Files", "*.xlsx")], title=f"Save {title.replace('_', ' ')} as Excel")
        if not file_path: return
        try:
            import openpyxl
            from openpyxl.styles import Font, PatternFill
            wb = openpyxl.Workbook()
            ws = wb.active
            ws.title = title[:31]
            ws.append(headers)
            fill = PatternFill(start_color="3533CD", end_color="3533CD", fill_type="solid")
            font = Font(color="FFFFFF", bold=True)
            for cell in ws[1]:
                cell.fill = fill
                cell.font = font
            for row in data:
                cleaned_row = [str(cell) if cell is not None else "" for cell in row]
                ws.append(cleaned_row)
            wb.save(file_path)
            self.display_success_notification(self.content_area, "Exported to Excel successfully!")
        except ImportError:
            messagebox.showerror("Dependency Error", "Please install openpyxl library.\nRun: pip install openpyxl")
        except Exception as e:
            messagebox.showerror("Export Error", f"Failed to export: {e}")

    def export_data_to_pdf(self, title, headers, data):
        file_path = filedialog.asksaveasfilename(defaultextension=".pdf", filetypes=[("PDF Files", "*.pdf")], title=f"Save {title.replace('_', ' ')} as PDF")
        if not file_path: return
        try:
            from reportlab.lib.pagesizes import letter, landscape
            from reportlab.platypus import SimpleDocTemplate, Table, TableStyle, Paragraph, Spacer
            from reportlab.lib import colors
            from reportlab.lib.styles import getSampleStyleSheet
            
            doc = SimpleDocTemplate(file_path, pagesize=landscape(letter))
            elements = []
            styles = getSampleStyleSheet()
            title_style = styles['Heading1']
            title_style.alignment = 1
            elements.append(Paragraph(title.replace("_", " "), title_style))
            elements.append(Spacer(1, 20))
            
            clean_headers = [str(h) for h in headers]
            clean_data = []
            for row in data:
                row_clean = []
                for cell in row:
                    val = str(cell) if cell is not None else "-"
                    if len(val) > 40: val = val[:37] + "..."
                    row_clean.append(val)
                clean_data.append(row_clean)
            
            table_data = [clean_headers] + clean_data
            
            pdf_table = Table(table_data)
            pdf_table.setStyle(TableStyle([
                ('BACKGROUND', (0, 0), (-1, 0), colors.HexColor("#3533CD")),
                ('TEXTCOLOR', (0, 0), (-1, 0), colors.whitesmoke),
                ('ALIGN', (0, 0), (-1, -1), 'CENTER'),
                ('FONTNAME', (0, 0), (-1, 0), 'Helvetica-Bold'),
                ('BOTTOMPADDING', (0, 0), (-1, 0), 12),
                ('BACKGROUND', (0, 1), (-1, -1), colors.HexColor("#F8F9FA")),
                ('GRID', (0, 0), (-1, -1), 1, colors.black)
            ]))
            elements.append(pdf_table)
            doc.build(elements)
            self.display_success_notification(self.content_area, "Exported to PDF successfully!")
        except ImportError:
            messagebox.showerror("Dependency Error", "Please install reportlab library.\nRun: pip install reportlab")
        except Exception as e:
            messagebox.showerror("Export Error", f"Failed to export: {e}")

    # ==========================================
    # SECTION 7: MAIN PAGES & DASHBOARDS
    # application pages and  data fetching.
    # ==========================================
    def render_dashboard_page(self): 
        ctk.CTkLabel(self.content_area, text="Dashboard", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(anchor="w", padx=40) 

        grid_container = ctk.CTkFrame(self.content_area, fg_color="transparent") 
        grid_container.pack(fill="x", padx=40, pady=10)

        left_stats = ctk.CTkFrame(grid_container, fg_color="transparent", width=250) 
        left_stats.pack(side="left", fill="y") 

        def create_stat(parent, title, val, color): 
            card = ctk.CTkFrame(parent, fg_color=self.card_color, corner_radius=25, height=130, width=250) 
            card.pack(fill="x", pady=5) 
            card.pack_propagate(False)
            ctk.CTkLabel(card, text=title, font=ctk.CTkFont(size=14), text_color="#64748B").place(x=25, y=15) 
            ctk.CTkLabel(card, text=val, font=ctk.CTkFont(size=28, weight="bold"), text_color="#0F172A").place(x=25, y=45) 
            ctk.CTkFrame(card, fg_color=color, width=6, height=60, corner_radius=10).place(x=0, y=35)

        b_count, c_count, total_profits = "0", "0", "0"
        conn = self.establish_db_connection() 
        if conn: 
            try: 
                cur = conn.cursor() 
                cur.execute("SELECT COUNT(*) FROM BOOK")
                b_count = str(cur.fetchone()[0])
                cur.execute("SELECT COUNT(*) FROM CUSTOMER") 
                c_count = str(cur.fetchone()[0])
                cur.execute("SELECT NVL(SUM(b.PRICE), 0) FROM COPY c JOIN BOOK b ON c.ISBN = b.ISBN WHERE c.CUSTOMER_ID IS NOT NULL")
                profits_row = cur.fetchone()
                total_profits = str(profits_row[0]) if profits_row else "0"
            finally: conn.close() 

        create_stat(left_stats, "Total Books", b_count, self.accent_blue) 
        create_stat(left_stats, "Customers", c_count, "#10B981") 
        create_stat(left_stats, "💰 Total Profits", f"{total_profits} EGP", "#F59E0B")

        timeline_card = ctk.CTkFrame(grid_container, fg_color="white", corner_radius=30, width=320, height=410) 
        timeline_card.pack(side="right", fill="y", padx=(25, 0)) 
        timeline_card.pack_propagate(False) 

        ctk.CTkLabel(timeline_card, text="Upcoming Events", font=ctk.CTkFont(size=18, weight="bold"), text_color="#181B28").pack(anchor="w", padx=25, pady=20) 
        
        scroll_timeline = ctk.CTkScrollableFrame(timeline_card, fg_color="transparent")
        scroll_timeline.pack(padx=10, fill="both", expand=True) 

        colors = ["#FF5A5F", "#9370DB", "#3B82F6", "#F59E0B"] 
        events_data = [] 

        conn = self.establish_db_connection() 
        if conn: 
            cur = conn.cursor() 
            cur.execute("SELECT NAME, TO_CHAR(EVENT_DATE, 'YYYY-MM-DD') FROM EVENT")
            events_data = cur.fetchall() 
            conn.close() 

        for i, event in enumerate(events_data): 
            color = colors[i % len(colors)] 
            pill = ctk.CTkFrame(scroll_timeline, fg_color=color, corner_radius=15, height=50) 
            pill.pack(fill="x", pady=5, padx=5) 
            ctk.CTkLabel(pill, text=f"📅 {event[0]} ({event[1]})", text_color="white", font=ctk.CTkFont(size=12, weight="bold")).pack(pady=10, padx=10)

        chart_card = ctk.CTkFrame(grid_container, fg_color="white", corner_radius=30, height=410)
        chart_card.pack(side="left", fill="both", expand=True, padx=(25, 0))
        chart_card.pack_propagate(False)

        ctk.CTkLabel(chart_card, text="📊 Top 5 Selling Books", font=ctk.CTkFont(size=18, weight="bold"), text_color="#181B28").pack(anchor="w", padx=25, pady=20)

        try:
            from matplotlib.figure import Figure
            from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
            
            top_books_data = []
            conn = self.establish_db_connection()
            if conn:
                try:
                    cur = conn.cursor()
                    cur.execute(
                        "SELECT * FROM ("
                        "SELECT b.TITLE, COUNT(c.COPY_NO) as cnt "
                        "FROM COPY c JOIN BOOK b ON c.ISBN = b.ISBN "
                        "WHERE c.CUSTOMER_ID IS NOT NULL "
                        "GROUP BY b.TITLE ORDER BY cnt DESC"
                        ") WHERE ROWNUM <= 5"
                    )
                    top_books_data = cur.fetchall()
                finally:
                    conn.close()
                    
            if top_books_data:
                names = [str(r[0])[:12]+".." if len(str(r[0]))>12 else str(r[0]) for r in top_books_data]
                counts = [int(r[1]) for r in top_books_data]
                
                fig = Figure(figsize=(5, 3), dpi=100)
                fig.patch.set_facecolor('#FFFFFF')
                ax = fig.add_subplot(111)
                ax.bar(names, counts, color='#3533CD', edgecolor='white', width=0.4)
                ax.set_facecolor('#FFFFFF')
                ax.spines['top'].set_visible(False)
                ax.spines['right'].set_visible(False)
                ax.spines['left'].set_color('#D1D5DB')
                ax.spines['bottom'].set_color('#D1D5DB')
                ax.tick_params(axis='x', colors='#374151', labelsize=8)
                ax.tick_params(axis='y', colors='#374151', labelsize=8)
                
                canvas = FigureCanvasTkAgg(fig, master=chart_card)
                canvas.draw()
                canvas.get_tk_widget().pack(fill="both", expand=True, padx=10, pady=(0, 20))
            else:
                ctk.CTkLabel(chart_card, text="No sales data available yet.", text_color="#64748B").pack(pady=30)
                
        except ImportError:
            ctk.CTkLabel(chart_card, text="⚠️ Please install matplotlib to view charts\n(pip install matplotlib)", text_color="#EF4444").pack(pady=30)
        except Exception as e:
            ctk.CTkLabel(chart_card, text=f"⚠️ Chart Error: {e}", text_color="#EF4444").pack(pady=30)

        rec_card = ctk.CTkFrame(self.content_area, fg_color="white", corner_radius=30)
        rec_card.pack(fill="both", expand=True, padx=40, pady=(10, 20))
        ctk.CTkLabel(rec_card, text="⭐ Staff Recommendations", font=ctk.CTkFont(size=20, weight="bold"), text_color="#181B28").pack(anchor="w", padx=30, pady=(20, 10))
        
        scroll_rec = ctk.CTkScrollableFrame(rec_card, fg_color="transparent", orientation="vertical", height=320)
        scroll_rec.pack(fill="both", expand=True, padx=20, pady=10)

        recom_data = []
        conn = self.establish_db_connection()
        if conn:
            try:
                cur = conn.cursor()
                cur.execute(
                    "SELECT b.ISBN, b.TITLE, r.REVIEW, b.GENRE, a.F_NAME || ' ' || a.L_NAME, b.PRICE "
                    "FROM RECOMMENDS r "
                    "JOIN BOOK b ON r.ISBN = b.ISBN "
                    "LEFT JOIN AUTHOR a ON b.AUTHOR_ID = a.AUTHOR_ID"
                )
                recom_data = cur.fetchall()
            finally: conn.close()

        for rec in recom_data:
            isbn_v  = rec[0]
            title_v = rec[1]
            review_val = rec[2]
            genre_v = rec[3] if rec[3] else ""
            author_v = rec[4] if rec[4] else ""
            price_v = rec[5] if rec[5] else ""

            item_frame = ctk.CTkFrame(scroll_rec, fg_color=self.card_color, corner_radius=20, height=160)
            item_frame.pack(fill="x", padx=10, pady=10)
            item_frame.pack_propagate(False)

            potential_img = os.path.join(IMG_DIR, f"{isbn_v}.png")
            if os.path.exists(potential_img):
                try:
                    raw_img = Image.open(potential_img)
                    book_img = ctk.CTkImage(light_image=raw_img, dark_image=raw_img, size=(90, 140))
                    ctk.CTkLabel(item_frame, text="", image=book_img).pack(side="left", padx=15, pady=10)
                except:
                    ctk.CTkLabel(item_frame, text="📖", font=ctk.CTkFont(size=40)).pack(side="left", padx=25)
            else:
                ctk.CTkLabel(item_frame, text="📖", font=ctk.CTkFont(size=40)).pack(side="left", padx=25)

            right_info = ctk.CTkFrame(item_frame, fg_color="transparent", width=160)
            right_info.pack(side="right", fill="y", padx=(0, 15), pady=10)
            right_info.pack_propagate(False)
            ctk.CTkLabel(right_info, text=f"📂 {genre_v}", font=ctk.CTkFont(size=12, weight="bold"), text_color=self.accent_blue, anchor="e").pack(anchor="e", pady=(15, 2))
            ctk.CTkLabel(right_info, text=f"✍️ {author_v}", font=ctk.CTkFont(size=11), text_color="#64748B", anchor="e", wraplength=150, justify="right").pack(anchor="e", pady=2)
            ctk.CTkLabel(right_info, text=f"💵 {price_v} EGP", font=ctk.CTkFont(size=13, weight="bold"), text_color="#10B981", anchor="e").pack(anchor="e", pady=(2, 0))

            text_container = ctk.CTkFrame(item_frame, fg_color="transparent")
            text_container.pack(side="left", fill="both", expand=True, padx=10, pady=10)

            ctk.CTkLabel(text_container, text=title_v, font=ctk.CTkFont(size=16, weight="bold"), text_color=self.accent_blue, anchor="w").pack(fill="x")
                 
            ctk.CTkLabel(text_container, text=review_val, font=ctk.CTkFont(size=13, slant="italic"), text_color="#4B5563", wraplength=500, justify="left", anchor="nw").pack(fill="both", expand=True, pady=(5, 0))

    def render_books_page(self, search_q=""): 
        header = ctk.CTkFrame(self.content_area, fg_color="transparent") 
        header.pack(fill="x", padx=40, pady=(0, 10)) 
        ctk.CTkLabel(header, text="📚 Books & Copies", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(side="left")
        ctk.CTkButton(header, text="+ Add New Book", fg_color=self.accent_blue, hover_color="#2A29A3", font=ctk.CTkFont(weight="bold"), height=40, corner_radius=10, command=lambda: self.navigate_to_page("books_form")).pack(side="right") 
        self.create_search_bar_widget(self.content_area, "Search by Title or ISBN...", self.render_books_page) 
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20))
    
        headers_b = ["Title", "ISBN", "Author ID", "Genre", "Price", "Copies Count"] 
        db_books = [] 
        conn = self.establish_db_connection() 
        if conn: 
            try: 
                cur = conn.cursor()
                sql = "SELECT b.TITLE, b.ISBN, b.AUTHOR_ID, b.GENRE, b.PRICE, (SELECT COUNT(*) FROM COPY c WHERE c.ISBN = b.ISBN) FROM BOOK b" 
                if search_q: 
                    sql += " WHERE UPPER(b.TITLE) LIKE UPPER(:1) OR b.ISBN LIKE :2" 
                    cur.execute(sql, [f'%{search_q}%', f'%{search_q}%'])
                else: cur.execute(sql) 
                db_books = [list(r) for r in cur.fetchall()] 
            finally: conn.close() 
            
        self.create_section_header(scroll, "📖 Books List (with Total Copies)", export_data=(headers_b, db_books, "Books_List")) 
        self.render_data_table(scroll, headers_b, db_books, "BOOK", "ISBN", 1, "books")

        headers_sold = ["Copy No", "ISBN", "Condition", "Signed", "Customer ID", "Purchase Date"]
        db_sold = []
        conn = self.establish_db_connection()
        if conn:
            try:
                cur = conn.cursor()
                sql_sold = "SELECT COPY_NO, ISBN, CONDITION, IS_SIGNED, CUSTOMER_ID, TO_CHAR(PURCHASE_DATE, 'YYYY-MM-DD') FROM COPY WHERE CUSTOMER_ID IS NOT NULL"
                if search_q:
                    sql_sold += " AND ISBN LIKE :1"
                    cur.execute(sql_sold, [f'%{search_q}%'])
                else:
                    cur.execute(sql_sold)
                db_sold = [list(r) for r in cur.fetchall()]
            finally:
                conn.close()
                
        self.create_section_header(scroll, "💰 Sold Copies", export_data=(headers_sold, db_sold, "Sold_Copies"))
        self.render_data_table(scroll, headers_sold, db_sold, "COPY", "COPY_NO", 0, "books")

        headers_avail = ["Copy No", "ISBN", "Condition", "Signed"]
        db_avail = []
        conn = self.establish_db_connection()
        if conn:
            try:
                cur = conn.cursor()
                sql_avail = "SELECT COPY_NO, ISBN, CONDITION, IS_SIGNED FROM COPY WHERE CUSTOMER_ID IS NULL"
                if search_q:
                    sql_avail += " AND ISBN LIKE :1"
                    cur.execute(sql_avail, [f'%{search_q}%'])
                else:
                    cur.execute(sql_avail)
                db_avail = [list(r) for r in cur.fetchall()]
            finally:
                conn.close()
                
        self.create_section_header(scroll, "🏬 Available Copies in Stock", export_data=(headers_avail, db_avail, "Available_Copies"))
        self.render_available_copies_table(scroll, headers_avail, db_avail)

    def render_authors_page(self, search_q=""):
        header = ctk.CTkFrame(self.content_area, fg_color="transparent") 
        header.pack(fill="x", padx=40, pady=(0, 10)) 
        ctk.CTkLabel(header, text="✍️ Authors", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(side="left") 
        ctk.CTkButton(header, text="+ Add Author", fg_color=self.accent_blue, hover_color="#2A29A3", font=ctk.CTkFont(weight="bold"), height=40, corner_radius=10, command=self.render_add_author_form).pack(side="right")
        self.create_search_bar_widget(self.content_area, "Search by Name...", self.render_authors_page) 
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        headers = ["Author ID", "First Name", "Last Name", "E-Mail", "Bio"] 
        data = [] 
        conn = self.establish_db_connection()
        if conn: 
            try: 
                cur = conn.cursor() 
                sql = "SELECT AUTHOR_ID, F_NAME, L_NAME, E_MAIL, BIO FROM AUTHOR" 
                if search_q: 
                    sql += " WHERE UPPER(F_NAME) LIKE UPPER(:1) OR UPPER(L_NAME) LIKE UPPER(:2)"
                    cur.execute(sql, [f'%{search_q}%', f'%{search_q}%']) 
                else: cur.execute(sql) 
                data = [list(r) for r in cur.fetchall()] 
            finally: conn.close() 
            
        self.create_section_header(scroll, "📋 Authors List", export_data=(headers, data, "Authors_List"))
        self.render_data_table(scroll, headers, data, "AUTHOR", "AUTHOR_ID", 0, "authors")

    def render_customers_page(self, search_q=""): 
        header = ctk.CTkFrame(self.content_area, fg_color="transparent") 
        header.pack(fill="x", padx=40, pady=(0, 10)) 
        ctk.CTkLabel(header, text="👥 Customers", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(side="left")
        ctk.CTkButton(header, text="+ Add Customer", fg_color=self.accent_blue, hover_color="#2A29A3", font=ctk.CTkFont(weight="bold"), height=40, corner_radius=10, command=self.render_add_customer_form).pack(side="right") 
        self.create_search_bar_widget(self.content_area, "Search by Name...", self.render_customers_page)
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        headers = ["Customer ID", "First Name", "Last Name", "E-Mail"] 
        data = [] 
        conn = self.establish_db_connection() 
        if conn: 
            try: 
                cur = conn.cursor() 
                sql = "SELECT CUSTOMER_ID, F_NAME, L_NAME, E_MAIL FROM CUSTOMER"
                if search_q: 
                    sql += " WHERE UPPER(F_NAME) LIKE UPPER(:1) OR UPPER(L_NAME) LIKE UPPER(:2)" 
                    cur.execute(sql, [f'%{search_q}%', f'%{search_q}%']) 
                else: cur.execute(sql)
                data = [list(r) for r in cur.fetchall()] 
            finally: conn.close() 
            
        self.create_section_header(scroll, "👥 Customers List", export_data=(headers, data, "Customers_List"))
        self.render_data_table(scroll, headers, data, "CUSTOMER", "CUSTOMER_ID", 0, "customers") 

    def render_staff_page(self, search_q=""): 
        header = ctk.CTkFrame(self.content_area, fg_color="transparent")
        header.pack(fill="x", padx=40, pady=(0, 10)) 
        ctk.CTkLabel(header, text="👔 Staff Management", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(side="left") 
        ctk.CTkButton(header, text="+ Add Staff", fg_color=self.accent_blue, hover_color="#2A29A3", font=ctk.CTkFont(weight="bold"), height=40, corner_radius=10, command=self.render_add_staff_form).pack(side="right")
        self.create_search_bar_widget(self.content_area, "Search by Name...", self.render_staff_page) 
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        headers = ["SSN", "First Name", "Last Name", "Role"] 
        data = [] 
        conn = self.establish_db_connection() 
        if conn:
            try: 
                cur = conn.cursor() 
                sql = "SELECT SSN, F_NAME, L_NAME, ROLE FROM STAFF" 
                if search_q: 
                    sql += " WHERE UPPER(F_NAME) LIKE UPPER(:1) OR UPPER(L_NAME) LIKE UPPER(:2)" 
                    cur.execute(sql, [f'%{search_q}%', f'%{search_q}%'])
                else: cur.execute(sql) 
                data = [list(r) for r in cur.fetchall()] 
            finally: conn.close() 
            
        self.create_section_header(scroll, "👔 Staff List", export_data=(headers, data, "Staff_List"))
        self.render_data_table(scroll, headers, data, "STAFF", "SSN", 0, "staff") 

    def render_events_page(self, search_q=""):
        header = ctk.CTkFrame(self.content_area, fg_color="transparent") 
        header.pack(fill="x", padx=40, pady=(0, 10)) 
        ctk.CTkLabel(header, text="📅 Events", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(side="left") 
        ctk.CTkButton(header, text="+ Add Event", fg_color=self.accent_blue, hover_color="#2A29A3", font=ctk.CTkFont(weight="bold"), height=40, corner_radius=10, command=self.render_add_event_form).pack(side="right")
        self.create_search_bar_widget(self.content_area, "Search by Event Name...", self.render_events_page) 
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        headers = ["Event ID", "Name", "Date", "Author ID"] 
        data = [] 
        conn = self.establish_db_connection()
        if conn: 
            try: 
                cur = conn.cursor() 
                sql = "SELECT EVENT_ID, NAME, TO_CHAR(EVENT_DATE, 'YYYY-MM-DD'), AUTHOR_ID FROM EVENT" 
                if search_q: 
                    sql += " WHERE UPPER(NAME) LIKE UPPER(:1)"
                    cur.execute(sql, [f'%{search_q}%']) 
                else: cur.execute(sql) 
                data = [list(r) for r in cur.fetchall()] 
            finally: conn.close() 
            
        self.create_section_header(scroll, "📅 Events List", export_data=(headers, data, "Events_List"))
        self.render_data_table(scroll, headers, data, "EVENT", "EVENT_ID", 0, "events") 

    def render_recommendations_page(self, search_q=""): 
        header = ctk.CTkFrame(self.content_area, fg_color="transparent") 
        header.pack(fill="x", padx=40, pady=(0, 10)) 
        ctk.CTkLabel(header, text="⭐ Recommendations", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(side="left") 
        ctk.CTkButton(header, text="+ Add Recommendation", fg_color=self.accent_blue, hover_color="#2A29A3", font=ctk.CTkFont(weight="bold"), height=40, corner_radius=10, command=self.render_add_recommendation_form).pack(side="right")
        self.create_search_bar_widget(self.content_area, "Search by Review Text...", self.render_recommendations_page) 
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        headers = ["Staff SSN", "ISBN", "Review"] 
        data = []
        conn = self.establish_db_connection() 
        if conn: 
            try: 
                cur = conn.cursor() 
                sql = "SELECT SSN, ISBN, REVIEW FROM RECOMMENDS" 
                if search_q: 
                    sql += " WHERE UPPER(REVIEW) LIKE UPPER(:1)"
                    cur.execute(sql, [f'%{search_q}%']) 
                else: cur.execute(sql) 
                data = [list(r) for r in cur.fetchall()] 
            finally: conn.close() 
            
        self.create_section_header(scroll, "⭐ Recommendations List", export_data=(headers, data, "Recommendations_List"))
        self.render_data_table(scroll, headers, data, "RECOMMENDS", "ISBN", 1, "recommendations")

    def render_settings_page(self): 
        ctk.CTkLabel(self.content_area, text="⚙️ Settings", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(anchor="w", padx=40, pady=(0, 10))
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 

        self.create_section_header(scroll, "🏛️ Library Information") 
        grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        grid.pack(fill="x", pady=(0, 15)) 
        grid.columnconfigure((0, 1), weight=1) 
        self.create_form_input(grid, "Library Name", "MNU Library", row=0, col=0) 
        self.create_form_input(grid, "Contact Email", "library@mnu.edu", row=0, col=1) 
        self.create_form_input(grid, "Phone", "+20 xxx xxx xxxx", row=1, col=0)
        self.create_form_input(grid, "Address", "Enter address", row=1, col=1) 
        btn_row = ctk.CTkFrame(scroll, fg_color="transparent") 
        btn_row.pack(fill="x", pady=10) 
        self.create_save_button(btn_row, "💾 Save Settings", command=lambda: self.display_success_notification(self.content_area, "Settings saved!")) 

    # ==========================================
    # SECTION 8: FORMS 
    # Input forms for Adding and Editing(Books, Authors, Customers)
    # ==========================================
    def open_sell_copy_dialog(self, copy_no):
        dialog = ctk.CTkToplevel(self)
        dialog.title("Sell Copy")
        dialog.geometry("400x450")
        dialog.configure(fg_color="white")
        dialog.attributes("-topmost", True)
        dialog.grab_set()

        ctk.CTkLabel(dialog, text=f"Sell Copy No: {copy_no}", font=ctk.CTkFont(size=18, weight="bold"), text_color=self.accent_blue).pack(pady=(25, 15))

        ctk.CTkLabel(dialog, text="Customer ID *", font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(anchor="w", padx=30)
        customer_entry = ctk.CTkEntry(dialog, placeholder_text="Enter Customer ID", height=42, corner_radius=10, fg_color="#F9FAFB", border_color="#D1D5DB", border_width=1, font=ctk.CTkFont(size=13))
        customer_entry.pack(fill="x", padx=30, pady=(4, 15))

        ctk.CTkLabel(dialog, text="Purchase Date *", font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(anchor="w", padx=30)
        date_entry = ctk.CTkEntry(dialog, placeholder_text="YYYY-MM-DD", height=42, corner_radius=10, fg_color="#F9FAFB", border_color="#D1D5DB", border_width=1, font=ctk.CTkFont(size=13))
        date_entry.pack(fill="x", padx=30, pady=(4, 5))

        def pick_date():
            top = ctk.CTkToplevel(dialog)
            top.title("Select Date")
            top.geometry("350x420")
            top.configure(fg_color="white")
            top.attributes("-topmost", True)
            top.grab_set()
            cal = Calendar(top, selectmode='day', date_pattern='yyyy-mm-dd', background=self.accent_blue, foreground='white', selectbackground=self.sidebar_color, normalbackground=self.card_color, headersbackground=self.accent_blue, headersforeground='white', weekendbackground=self.card_color, weekendforeground=self.accent_blue)
            cal.pack(pady=20, padx=20, fill="both", expand=True)
            def set_date():
                date_entry.delete(0, 'end')
                date_entry.insert(0, cal.get_date())
                top.destroy()
            ctk.CTkButton(top, text="Confirm Selection", command=set_date, fg_color=self.accent_blue, hover_color="#2A29A3", corner_radius=12, height=40, font=ctk.CTkFont(weight="bold")).pack(pady=(0, 20), padx=20, fill="x")

        ctk.CTkButton(dialog, text="🗓️ Pick Date", width=160, height=35, fg_color=self.accent_blue, hover_color="#2A29A3", corner_radius=8, command=pick_date).pack(pady=(0, 20))

        def confirm_sale():
            cust_id = customer_entry.get().strip()
            purch_date = date_entry.get().strip()
            if not cust_id or not purch_date:
                messagebox.showwarning("Warning", "Please enter Customer ID and Purchase Date!", parent=dialog)
                return
            
            conn = self.establish_db_connection()
            if not conn:
                return
                
            try:
                cur = conn.cursor()
                cur.execute("SELECT COUNT(*) FROM CUSTOMER WHERE CUSTOMER_ID = :1", [cust_id])
                if cur.fetchone()[0] == 0:
                    conn.close()
                    if messagebox.askyesno("New User", f"Customer ID '{cust_id}' not found!\nThis is a NEW USER.\nWould you like to enter their missing details now?", parent=dialog):
                        self.open_quick_add_customer_dialog(dialog, cust_id, purch_date, copy_no)
                    return

                cur.execute("UPDATE COPY SET CUSTOMER_ID = :1, PURCHASE_DATE = TO_DATE(:2, 'YYYY-MM-DD') WHERE COPY_NO = :3", [cust_id, purch_date, copy_no])
                conn.commit()
                dialog.destroy()
                self.display_success_notification(self.content_area, f"Copy {copy_no} sold successfully!")
                self.navigate_to_page("books")
            except Exception as e:
                messagebox.showerror("Error", str(e), parent=dialog)
            finally:
                try: conn.close()
                except: pass

        ctk.CTkButton(dialog, text="✔️ Confirm Sale", height=45, corner_radius=12, fg_color="#10B981", hover_color="#059669", font=ctk.CTkFont(size=15, weight="bold"), command=confirm_sale).pack(fill="x", padx=30, pady=(5, 10))
        ctk.CTkButton(dialog, text="✕ Cancel", height=40, corner_radius=12, fg_color="#6B7280", hover_color="#4B5563", font=ctk.CTkFont(size=13, weight="bold"), command=dialog.destroy).pack(fill="x", padx=30)

    def open_quick_add_customer_dialog(self, parent_dialog, cust_id, purch_date, copy_no):
        new_cust_dialog = ctk.CTkToplevel(self)
        new_cust_dialog.title("Add New Customer")
        new_cust_dialog.geometry("400x420")
        new_cust_dialog.configure(fg_color="white")
        new_cust_dialog.attributes("-topmost", True)
        new_cust_dialog.grab_set()

        ctk.CTkLabel(new_cust_dialog, text=f"New Customer Details", font=ctk.CTkFont(size=18, weight="bold"), text_color=self.accent_blue).pack(pady=(25, 15))

        ctk.CTkLabel(new_cust_dialog, text=f"Customer ID: {cust_id}", font=ctk.CTkFont(size=13, weight="bold"), text_color="#6B7280").pack(pady=(0, 10))

        f_name_entry = ctk.CTkEntry(new_cust_dialog, placeholder_text="First Name *", height=42, corner_radius=10, fg_color="#F9FAFB", border_color="#D1D5DB", border_width=1)
        f_name_entry.pack(fill="x", padx=30, pady=5)

        l_name_entry = ctk.CTkEntry(new_cust_dialog, placeholder_text="Last Name *", height=42, corner_radius=10, fg_color="#F9FAFB", border_color="#D1D5DB", border_width=1)
        l_name_entry.pack(fill="x", padx=30, pady=5)

        email_entry = ctk.CTkEntry(new_cust_dialog, placeholder_text="Email (Optional)", height=42, corner_radius=10, fg_color="#F9FAFB", border_color="#D1D5DB", border_width=1)
        email_entry.pack(fill="x", padx=30, pady=15)

        def save_and_sell():
            f_name = f_name_entry.get().strip()
            l_name = l_name_entry.get().strip()
            email = email_entry.get().strip()

            if not f_name or not l_name:
                messagebox.showwarning("Warning", "First Name and Last Name are required!", parent=new_cust_dialog)
                return

            conn = self.establish_db_connection()
            if conn:
                try:
                    cur = conn.cursor()
                    cur.execute("INSERT INTO CUSTOMER (CUSTOMER_ID, F_NAME, L_NAME, E_MAIL) VALUES (:1, :2, :3, :4)", [cust_id, f_name, l_name, email])
                    cur.execute("UPDATE COPY SET CUSTOMER_ID = :1, PURCHASE_DATE = TO_DATE(:2, 'YYYY-MM-DD') WHERE COPY_NO = :3", [cust_id, purch_date, copy_no])
                    conn.commit()
                    new_cust_dialog.destroy()
                    parent_dialog.destroy()
                    self.display_success_notification(self.content_area, f"Customer added & Copy {copy_no} sold!")
                    self.navigate_to_page("books")
                except Exception as e:
                    messagebox.showerror("Error", str(e), parent=new_cust_dialog)
                finally:
                    conn.close()

        ctk.CTkButton(new_cust_dialog, text="✔️ Save & Complete Sale", height=45, corner_radius=12, fg_color="#10B981", hover_color="#059669", font=ctk.CTkFont(size=15, weight="bold"), command=save_and_sell).pack(fill="x", padx=30, pady=(5, 10))
                      
        ctk.CTkButton(new_cust_dialog, text="✕ Cancel", height=40, corner_radius=12, fg_color="#6B7280", hover_color="#4B5563", font=ctk.CTkFont(size=13, weight="bold"), command=new_cust_dialog.destroy).pack(fill="x", padx=30)

    def open_add_copy_dialog(self, isbn):
        dialog = ctk.CTkToplevel(self)
        dialog.title("Add New Copies")
        dialog.geometry("400x380")
        dialog.configure(fg_color="white")
        dialog.attributes("-topmost", True)
        dialog.grab_set()

        ctk.CTkLabel(dialog, text=f"Add Copies for Book ISBN:\n{isbn}", font=ctk.CTkFont(size=18, weight="bold"), text_color=self.accent_blue).pack(pady=(25, 15))

        num_copies_entry = ctk.CTkEntry(dialog, placeholder_text="Number of copies (e.g. 5)", height=42, corner_radius=10)
        num_copies_entry.pack(fill="x", padx=30, pady=5)
        
        c_cond_combo = ctk.CTkOptionMenu(dialog, values=["New", "Good", "Fair", "Poor"], height=42, corner_radius=10, button_color=self.accent_blue)
        c_cond_combo.pack(fill="x", padx=30, pady=5)

        signed_switch = ctk.CTkSwitch(dialog, text="Is Signed?", font=ctk.CTkFont(size=13))
        signed_switch.pack(padx=30, pady=15, anchor="w")

        def save_new_copies():
            num_copies_str = num_copies_entry.get().strip()
            if not num_copies_str or not num_copies_str.isdigit() or int(num_copies_str) <= 0:
                messagebox.showwarning("Warning", "Please enter a valid positive number of copies!", parent=dialog)
                return
            
            num_copies = int(num_copies_str)
            is_signed_val = "Yes" if signed_switch.get() == 1 else "No"
            cond_val = c_cond_combo.get()
            
            conn = self.establish_db_connection()
            if conn:
                try:
                    cur = conn.cursor()
                    cur.execute("SELECT COPY_NO FROM COPY")
                    existing_copies = cur.fetchall()
                    max_copy_no = 0
                    for row in existing_copies:
                        try:
                            val = int(row[0])
                            if val > max_copy_no:
                                max_copy_no = val
                        except (ValueError, TypeError):
                            pass
                             
                    for _ in range(num_copies):
                        max_copy_no += 1
                        new_copy_no = str(max_copy_no)
                        cur.execute("INSERT INTO COPY (COPY_NO, ISBN, CONDITION, IS_SIGNED) VALUES (:1, :2, :3, :4)", [new_copy_no, isbn, cond_val, is_signed_val])
                    
                    conn.commit()
                    dialog.destroy()
                    self.display_success_notification(self.content_area, f"{num_copies} Copies added successfully!")
                    self.navigate_to_page("books")
                except Exception as e:
                    messagebox.showerror("Error", str(e), parent=dialog)
                finally:
                    conn.close()

        ctk.CTkButton(dialog, text="✔️ Save Copies", height=45, corner_radius=12, fg_color="#10B981", hover_color="#059669", font=ctk.CTkFont(size=15, weight="bold"), command=save_new_copies).pack(fill="x", padx=30, pady=(5, 10))
        ctk.CTkButton(dialog, text="✕ Cancel", height=40, corner_radius=12, fg_color="#6B7280", hover_color="#4B5563", font=ctk.CTkFont(size=13, weight="bold"), command=dialog.destroy).pack(fill="x", padx=30)

    def render_add_book_form(self): 
        ctk.CTkLabel(self.content_area, text="📚 Add New Book", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(anchor="w", padx=40, pady=(0, 10))
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        self.create_section_header(scroll, "📖 Book Information") 
        book_grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        book_grid.pack(fill="x", pady=(0, 15)) 
        book_grid.columnconfigure((0, 1), weight=1) 
        b_title = self.create_form_input(book_grid, "Title *", "Enter book title", row=0, col=0) 
        b_isbn = self.create_form_input(book_grid, "ISBN *", "e.g. 978-3-16...", row=0, col=1)
        b_genre = self.create_dropdown_menu(book_grid, "Genre *", ["Fiction", "Non-Fiction", "Science", "History", "Sci-Fi", "Novel", "Dystopian", "Fantasy", "Other"], row=1, col=0) 
        b_price = self.create_form_input(book_grid, "Price *", "e.g. 14.99", row=1, col=1) 
        b_date = self.create_form_input(book_grid, "Release Date", "YYYY-MM-DD", row=2, col=0)
        
        ctk.CTkButton(book_grid, text="🗓️", width=35, height=35, fg_color=self.accent_blue, corner_radius=8, command=lambda: self.open_calendar_selector(b_date)).grid(row=2, column=0, padx=(0, 15), sticky="e", pady=8)

        author_options = [] 
        conn = self.establish_db_connection() 
        if conn: 
            cur = conn.cursor() 
            cur.execute("SELECT AUTHOR_ID, F_NAME, L_NAME FROM AUTHOR ORDER BY AUTHOR_ID") 
            author_options = [f"{r[0]} - {r[1]} {r[2]}" for r in cur]
            conn.close() 
        b_auth_dropdown = self.create_dropdown_menu(book_grid, "Select Author *", author_options if author_options else ["Add Author First"], row=2, col=1) 
        self.create_section_header(scroll, "📋 Copy Details") 
        copy_grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        copy_grid.pack(fill="x", pady=(0, 20)) 
        copy_grid.columnconfigure((0, 1), weight=1) 
        c_no = self.create_form_input(copy_grid, "Number of Copies", "e.g. 1", row=0, col=0)
        c_cond = self.create_dropdown_menu(copy_grid, "Condition", ["New", "Good", "Fair", "Poor"], row=0, col=1) 
        signed_frame = ctk.CTkFrame(copy_grid, fg_color="transparent") 
        signed_frame.grid(row=1, column=0, padx=15, pady=8, sticky="w") 
        ctk.CTkLabel(signed_frame, text="Is Signed?", font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(side="left", padx=(0, 10)) 
        signed_switch = ctk.CTkSwitch(signed_frame, text="Yes", font=ctk.CTkFont(size=13)) 
        signed_switch.pack(side="left") 
        self.create_section_header(scroll, "🖼️ Book Cover (Optional)") 
        img_frame = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20)
        img_frame.pack(fill="x", pady=(0, 20)) 
        ctk.CTkLabel(img_frame, text="Upload book cover image", font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(side="left", padx=20, pady=15) 
        self.btn_img = ctk.CTkButton(img_frame, text="📁 Choose File", fg_color="#64748B", hover_color="#475569", height=35, command=lambda: self.prompt_image_selection(self.btn_img)) 
        self.btn_img.pack(side="right", padx=20, pady=15)

        def save_book_logic(): 
            auth_id = b_auth_dropdown.get().split(" - ")[0] if " - " in b_auth_dropdown.get() else "" 
            isbn_v = b_isbn.get()
            book_data = [isbn_v, b_title.get(), auth_id, b_genre.get(), b_price.get()] 
            
            if all([b_title.get(), isbn_v, auth_id]): 
                conn = self.establish_db_connection()
                if conn: 
                    try: 
                        cur = conn.cursor() 
                        cur.execute("INSERT INTO BOOK (ISBN, TITLE, AUTHOR_ID, GENRE, PRICE) VALUES (:1, :2, :3, :4, :5)", book_data)
                        if self.book_image_path:
                            dest = os.path.join(IMG_DIR, f"{isbn_v}.png")
                            shutil.copy(self.book_image_path, dest)
                            
                        if c_no.get(): 
                            try:
                                num_copies = int(c_no.get().strip())
                            except ValueError:
                                num_copies = 0
                            
                            if num_copies > 0:
                                is_signed_val = "Yes" if signed_switch.get() == 1 else "No" 
                                
                                cur.execute("SELECT COPY_NO FROM COPY")
                                existing_copies = cur.fetchall()
                                max_c = 0
                                for r in existing_copies:
                                    try:
                                        val = int(r[0])
                                        if val > max_c: max_c = val
                                    except: pass
                                
                                for _ in range(num_copies):
                                    max_c += 1
                                    cur.execute("INSERT INTO COPY (COPY_NO, ISBN, CONDITION, IS_SIGNED) VALUES (:1, :2, :3, :4)", [str(max_c), isbn_v, c_cond.get(), is_signed_val])
                                    
                        conn.commit() 
                        self.display_success_notification(self.content_area, "Book saved successfully!") 
                        self.navigate_to_page("books") 
                    except Exception as e: messagebox.showerror("Save Error", str(e))
                    finally: conn.close() 
            else: messagebox.showwarning("Warning", "Title, ISBN and Author are required!") 

        btn_row = ctk.CTkFrame(scroll, fg_color="transparent") 
        btn_row.pack(fill="x", pady=10) 
        self.create_save_button(btn_row, "💾 Save Book", command=save_book_logic) 
        self.create_cancel_button(btn_row, command=lambda: self.navigate_to_page("books")) 

    def render_add_author_form(self): 
        for widget in self.content_area.winfo_children(): widget.destroy() 
        self.update_sidebar_active_state("authors") 
        ctk.CTkLabel(self.content_area, text="✍️ Add Author", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(anchor="w", padx=40, pady=(0, 10)) 
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent")
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        self.create_section_header(scroll, "👤 Author Information") 
        grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        grid.pack(fill="x", pady=(0, 15)) 
        grid.columnconfigure((0, 1), weight=1) 
        a_id = self.create_form_input(grid, "Author ID *", "e.g. 1", row=0, col=0)
        a_fname = self.create_form_input(grid, "First Name *", "Enter first name", row=0, col=1) 
        a_lname = self.create_form_input(grid, "Last Name *", "Enter last name", row=1, col=0) 
        a_email = self.create_form_input(grid, "E-Mail *", "author@example.com", row=1, col=1) 
        bio_frame = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        bio_frame.pack(fill="x", pady=(0, 20)) 
        ctk.CTkLabel(bio_frame, text="Bio", font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(anchor="w", padx=15, pady=(12, 4)) 
        a_bio = ctk.CTkTextbox(bio_frame, height=100, corner_radius=10, font=ctk.CTkFont(size=13))
        a_bio.pack(fill="x", padx=15, pady=(0, 12)) 

        def save_author_logic(): 
            data = [a_id.get(), a_fname.get(), a_lname.get(), a_bio.get("1.0", "end-1c"), a_email.get()] 
            if all([a_id.get(), a_fname.get(), a_lname.get()]): 
                conn = self.establish_db_connection() 
                if conn: 
                    try: 
                        cur = conn.cursor()
                        cur.execute("INSERT INTO AUTHOR (AUTHOR_ID, F_NAME, L_NAME, BIO, E_MAIL) VALUES (:1, :2, :3, :4, :5)", data) 
                        conn.commit()
                        self.display_success_notification(self.content_area, "Author saved!") 
                        self.navigate_to_page("authors") 
                    except Exception as e: messagebox.showerror("Save Error", str(e)) 
                    finally: conn.close() 
            else: messagebox.showwarning("Warning", "Fill required fields!")
        btn_row = ctk.CTkFrame(scroll, fg_color="transparent") 
        btn_row.pack(fill="x", pady=10) 
        self.create_save_button(btn_row, "💾 Save Author", command=save_author_logic) 
        self.create_cancel_button(btn_row, command=lambda: self.navigate_to_page("authors")) 

    def render_add_customer_form(self): 
        for widget in self.content_area.winfo_children(): widget.destroy() 
        self.update_sidebar_active_state("customers") 
        ctk.CTkLabel(self.content_area, text="👥 Add Customer", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(anchor="w", padx=40, pady=(0, 10))
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        self.create_section_header(scroll, "👤 Customer Information") 
        grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        grid.pack(fill="x", pady=(0, 15)) 
        grid.columnconfigure((0, 1), weight=1) 
        c_id = self.create_form_input(grid, "Customer ID *", "e.g. 101", row=0, col=0)
        c_fname = self.create_form_input(grid, "First Name *", "Enter first name", row=0, col=1) 
        c_lname = self.create_form_input(grid, "Last Name *", "Enter last name", row=1, col=0) 
        c_email = self.create_form_input(grid, "E-Mail *", "customer@example.com", row=1, col=1) 
        self.create_section_header(scroll, "🛒 Purchase Details (Optional)") 
        purchase_grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        purchase_grid.pack(fill="x", pady=(0, 20)) 
        purchase_grid.columnconfigure((0, 1), weight=1) 
        self.create_form_input(purchase_grid, "ISBN (Book Purchased)", "e.g. 978-...", row=0, col=0)
        p_date = self.create_form_input(purchase_grid, "Purchase Date", "YYYY-MM-DD", row=0, col=1) 
        
        ctk.CTkButton(purchase_grid, text="🗓️", width=35, height=35, fg_color=self.accent_blue, corner_radius=8, command=lambda: self.open_calendar_selector(p_date)).grid(row=0, column=1, padx=(0, 15), sticky="e", pady=8)

        def save_customer_logic(): 
            data = [c_id.get(), c_fname.get(), c_lname.get(), c_email.get()] 
            if all([c_id.get(), c_fname.get(), c_lname.get()]): 
                conn = self.establish_db_connection()
                if conn: 
                    try: 
                        cur = conn.cursor() 
                        cur.execute("INSERT INTO CUSTOMER (CUSTOMER_ID, F_NAME, L_NAME, E_MAIL) VALUES (:1, :2, :3, :4)", data) 
                        conn.commit()
                        self.display_success_notification(self.content_area, "Customer saved!") 
                        self.navigate_to_page("customers") 
                    except Exception as e: messagebox.showerror("Save Error", str(e)) 
                    finally: conn.close()
            else: messagebox.showwarning("Warning", "Required fields missing!") 
        btn_row = ctk.CTkFrame(scroll, fg_color="transparent") 
        btn_row.pack(fill="x", pady=10) 
        self.create_save_button(btn_row, "💾 Save Customer", command=save_customer_logic) 
        self.create_cancel_button(btn_row, command=lambda: self.navigate_to_page("customers")) 

    def render_add_staff_form(self): 
        for widget in self.content_area.winfo_children(): widget.destroy()
        self.update_sidebar_active_state("staff") 
        ctk.CTkLabel(self.content_area, text="👔 Add Staff Member", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(anchor="w", padx=40, pady=(0, 10)) 
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        self.create_section_header(scroll, "👤 Staff Information") 
        grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20)
        grid.pack(fill="x", pady=(0, 20)) 
        grid.columnconfigure((0, 1), weight=1) 
        s_ssn = self.create_form_input(grid, "SSN *", "e.g. 2001", row=0, col=0)
        s_fname = self.create_form_input(grid, "First Name *", "Enter first name", row=0, col=1) 
        s_lname = self.create_form_input(grid, "Last Name *", "Enter last name", row=1, col=0) 
        s_role = self.create_dropdown_menu(grid, "Role *", ["Librarian", "Manager", "Assistant", "Cashier", "Security"], row=1, col=1) 

        def save_staff_logic(): 
            data = [s_ssn.get(), s_fname.get(), s_lname.get(), s_role.get()] 
            if all([s_ssn.get(), s_fname.get(), s_lname.get()]): 
                conn = self.establish_db_connection()
                if conn: 
                    try: 
                        cur = conn.cursor() 
                        cur.execute("INSERT INTO STAFF (SSN, F_NAME, L_NAME, ROLE) VALUES (:1, :2, :3, :4)", data)
                        conn.commit() 
                        self.display_success_notification(self.content_area, "Staff member saved!") 
                        self.navigate_to_page("staff") 
                    except Exception as e: messagebox.showerror("Save Error", str(e))
                    finally: conn.close() 
            else: messagebox.showwarning("Warning", "Fill required fields!") 
        btn_row = ctk.CTkFrame(scroll, fg_color="transparent") 
        btn_row.pack(fill="x", pady=10) 
        self.create_save_button(btn_row, "💾 Save Staff Member", command=save_staff_logic) 
        self.create_cancel_button(btn_row, command=lambda: self.navigate_to_page("staff")) 

    def render_add_event_form(self):
        for widget in self.content_area.winfo_children(): widget.destroy() 
        self.update_sidebar_active_state("events") 
        ctk.CTkLabel(self.content_area, text="📅 Add Event", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(anchor="w", padx=40, pady=(0, 10)) 

        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent") 
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        self.create_section_header(scroll, "📋 Event Information")
        grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        grid.pack(fill="x", pady=(0, 20)) 
        grid.columnconfigure((0, 1), weight=1) 
        e_id = self.create_form_input(grid, "Event ID *", "e.g. 301", row=0, col=0)
        e_name = self.create_form_input(grid, "Event Name *", "Enter event name", row=0, col=1) 
        e_date = self.create_form_input(grid, "Date *", "YYYY-MM-DD", row=1, col=0) 
        e_host = self.create_form_input(grid, "Author ID (Host) *", "e.g. 1", row=1, col=1) 
        
        ctk.CTkButton(grid, text="🗓️", width=35, height=35, fg_color=self.accent_blue, corner_radius=8, command=lambda: self.open_calendar_selector(e_date)).grid(row=1, column=0, padx=(0, 15), sticky="e", pady=8)

        def save_event_logic(): 
            data = [e_id.get(), e_name.get(), e_date.get(), e_host.get()] 
            if all(data): 
                conn = self.establish_db_connection()
                if conn: 
                    try: 
                        cur = conn.cursor() 
                        cur.execute("INSERT INTO EVENT (EVENT_ID, NAME, EVENT_DATE, AUTHOR_ID) VALUES (:1, :2, TO_DATE(:3, 'YYYY-MM-DD'), :4)", data)
                        conn.commit() 
                        self.display_success_notification(self.content_area, "Event saved!") 
                        self.navigate_to_page("events") 
                    except Exception as e: messagebox.showerror("Save Error", str(e))
                    finally: conn.close() 
            else: messagebox.showwarning("Warning", "Fill all required fields!") 
        btn_row = ctk.CTkFrame(scroll, fg_color="transparent") 
        btn_row.pack(fill="x", pady=10) 
        self.create_save_button(btn_row, "💾 Save Event", command=save_event_logic) 
        self.create_cancel_button(btn_row, command=lambda: self.navigate_to_page("events"))

    def render_add_recommendation_form(self): 
        for widget in self.content_area.winfo_children(): widget.destroy() 
        self.update_sidebar_active_state("recommendations") 

        self.book_image_path = None 
        ctk.CTkLabel(self.content_area, text="⭐ Add Recommendation", font=ctk.CTkFont(size=32, weight="bold"), text_color="#181B28").pack(anchor="w", padx=40, pady=(0, 10)) 
        scroll = ctk.CTkScrollableFrame(self.content_area, fg_color="transparent")
        scroll.pack(fill="both", expand=True, padx=40, pady=(0, 20)) 
        self.create_section_header(scroll, "📝 Recommendation Details") 
        grid = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        grid.pack(fill="x", pady=(0, 15)) 
        grid.columnconfigure((0, 1), weight=1) 

        staff_options = []
        isbn_options = []
        conn = self.establish_db_connection()
        if conn:
            cur = conn.cursor()
            cur.execute("SELECT SSN, F_NAME FROM STAFF")
            staff_options = [f"{r[0]} - {r[1]}" for r in cur]
            cur.execute("SELECT ISBN, TITLE FROM BOOK")
            isbn_options = [f"{r[0]} - {r[1]}" for r in cur]
            conn.close()

        r_ssn = self.create_dropdown_menu(grid, "Select Staff (SSN) *", staff_options if staff_options else ["Add Staff First"], row=0, col=0)
        r_isbn = self.create_dropdown_menu(grid, "Select Book (ISBN) *", isbn_options if isbn_options else ["Add Book First"], row=0, col=1)

        self.create_section_header(scroll, "🖼️ Book Cover (Optional)") 
        img_frame = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20)
        img_frame.pack(fill="x", pady=(0, 20)) 
        ctk.CTkLabel(img_frame, text="Upload book cover image for Dashboard", font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(side="left", padx=20, pady=15) 
        self.btn_img = ctk.CTkButton(img_frame, text="📁 Choose File", fg_color="#64748B", hover_color="#475569", height=35, command=lambda: self.prompt_image_selection(self.btn_img)) 
        self.btn_img.pack(side="right", padx=20, pady=15)

        review_frame = ctk.CTkFrame(scroll, fg_color=self.card_color, corner_radius=20) 
        review_frame.pack(fill="x", pady=(0, 20)) 
        ctk.CTkLabel(review_frame, text="Review *", font=ctk.CTkFont(size=13, weight="bold"), text_color="#374151").pack(anchor="w", padx=15, pady=(12, 4)) 
        r_text = ctk.CTkTextbox(review_frame, height=100, corner_radius=10, font=ctk.CTkFont(size=13)) 
        r_text.pack(fill="x", padx=15, pady=(0, 12)) 

        def save_recom_logic():
            ssn_v = r_ssn.get().split(" - ")[0] if " - " in r_ssn.get() else ""
            isbn_v = r_isbn.get().split(" - ")[0] if " - " in r_isbn.get() else ""
            data = [ssn_v, isbn_v, r_text.get("1.0", "end-1c")] 
            if all([ssn_v, isbn_v]): 
                conn = self.establish_db_connection() 
                if conn: 
                    try: 
                        cur = conn.cursor()
                        cur.execute("INSERT INTO RECOMMENDS (SSN, ISBN, REVIEW) VALUES (:1, :2, :3)", data) 
                        if self.book_image_path and isbn_v:
                            dest = os.path.join(IMG_DIR, f"{isbn_v}.png")
                            shutil.copy(self.book_image_path, dest)
                        conn.commit() 
                        self.display_success_notification(self.content_area, "Recommendation saved!")
                        self.navigate_to_page("recommendations") 
                    except Exception as e: messagebox.showerror("Error", str(e))
                    finally: conn.close() 
            else: messagebox.showwarning("Warning", "Select Staff and Book!")

        btn_row = ctk.CTkFrame(scroll, fg_color="transparent") 
        btn_row.pack(fill="x", pady=10) 
        self.create_save_button(btn_row, "💾 Save Recommendation", command=save_recom_logic) 
        self.create_cancel_button(btn_row, command=lambda: self.navigate_to_page("recommendations")) 

# ==========================================
# SECTION 9: APPLICATION ENTRY POINT
# Run the main loop of the application.
# ==========================================
if __name__ == "__main__": 
    app = ModernLibraryApp() 
    app.mainloop()