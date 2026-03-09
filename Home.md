```CalendarPage.tsx
'use client'

import { useState, useEffect } from "react"
import {
  startOfMonth,
  endOfMonth,
  eachWeekOfInterval,
  eachDayOfInterval,
  endOfWeek,
  addMonths,
  subMonths,
} from "date-fns"
import { CalendarHeader } from "@/features/calendar/CalendarHeader"
import { CalendarBody } from "@/features/calendar/CalendarBody"
import { CalendarNav } from "@/features/calendar/CalendarNav"
import type { DateList, Schedule } from "@/types/calendar"

export default function CalendarPage() {
  const [currentDate, setCurrentDate] = useState(new Date())
  const [dateList, setDateList] = useState<DateList>([])

  useEffect(() => {
    const fetchSchedules = async () => {
      const res = await fetch("/api/schedules")
      const schedules: Schedule[] = await res.json()

      const weeks = eachWeekOfInterval({
        start: startOfMonth(currentDate),
        end: endOfMonth(currentDate),
      })

      const list: DateList = weeks.map((week) =>
        eachDayOfInterval({ start: week, end: endOfWeek(week) }).map((date) => ({
          date,
          schedules: [],
        }))
      )

      setDateList(list)
    }

    fetchSchedules()
  }, [currentDate])

  return (
    <div className="container mx-auto p-4">
      <CalendarNav
        currentDate={currentDate}
        onPrev={() => setCurrentDate(subMonths(currentDate, 1))}
        onNext={() => setCurrentDate(addMonths(currentDate, 1))}
        onToday={() => setCurrentDate(new Date())}
      />
      <CalendarHeader />
      <CalendarBody dateList={dateList} currentDate={currentDate} />
    </div>
  )
}

```