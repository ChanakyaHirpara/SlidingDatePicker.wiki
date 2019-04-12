## Welcome to the SlidingDatePicker wiki!

![](https://im4.ezgif.com/tmp/ezgif-4-05e8dfb783cc.gif)

### How to use this Lib 

    @IBOutlet weak var datePicker: SlidingDatePicker!
    @IBOutlet weak var dateLbl: UILabel!
    var currentSelectedDate : Date? = nil
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
        
        // maximum is the maximum number of component(eg. day, month, year) allowed from current date
        // below code display total 1 month date list as it has maximum value 1 and component is month
        datePicker.initWith(maximum: 1, component: Calendar.Component.month)
        datePicker.dateSelectionAction = { (date, dateInfo) in
            self.currentSelectedDate = date
            self.dateLbl.text = "\(dateInfo.DayNumber)(\(dateInfo.DayString))-\(dateInfo.MonthString)-\(dateInfo.YearString)"
        }
    }