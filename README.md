Se requiere crear una pantalla para el perfil de Marketing / Recruiting en donde puedan gestionar los referidos de los soulvers.
<img width="1341" height="631" alt="image" src="https://github.com/user-attachments/assets/de5240c9-2ab5-47c5-9d67-3bcaa87009b3" />

html-js:
import React, {
  useState,
  useEffect,
  useRef,
  useMemo,
  useCallback,
} from "react";
import "./PplComponent.css";
import NavComponent from "../NavComponent/NavComponent";
import lupa from "../../assets/images/icons8-search-20.png";
import CardsPplComponent from "./CardsPplComponent";
import CardRecr from "../CardsRecrComponent/CardsRecr";
import { Tooltip } from "react-tooltip";

const MKT_USERS = [
  { id: "mkt1", name: "Jhonn Emanuel Filigrana" },
  { id: "mkt2", name: "Sara Puerta Bustamante" },
  { id: "mkt3", name: "Maria Paula Ossa Echeverry" },
  { id: "mkt4", name: "Andres Felipe Herrera" },
  { id: "mkt5", name: "Laura Sofia Giraldo" },
];

const INITIAL_ALL_USERS = [
  {
    id: "item-1",
    type: "Referral",
    status: "Open",
    name: "Maria Paula Ossa Echeverry",
    referredBy: "Sara Puerta Bustamante",
    date: "Jul 10 2025",
    count: 5,
    initials: "MO",
    assignedMktUserId: "mkt1",
    creationDate: "2025-07-10T10:00:00Z",
    selectedMktUser: null,
  },
  {
    id: "item-2",
    type: "Referral",
    status: "Open",
    name: "Juan Perez",
    referredBy: "Andres Felipe Herrera",
    date: "Jul 1 2025",
    count: 2,
    initials: "JP",
    assignedMktUserId: "mkt2",
    creationDate: "2025-07-01T15:30:00Z",
    selectedMktUser: null,
  },
  {
    id: "item-3",
    type: "Referral",
    status: "Open",
    name: "Laura Gómez",
    referredBy: "Referral Uno",
    date: "Jul 18 2025",
    count: 1,
    initials: "LG",
    assignedMktUserId: "mkt1",
    creationDate: "2025-07-18T12:00:00Z",
    selectedMktUser: null,
  },
  {
    id: "item-4",
    type: "Referral",
    status: "Open",
    name: "Carlos Sanchez",
    referredBy: "Referral Dos",
    date: "Jul 20 2025",
    count: 3,
    initials: "CS",
    assignedMktUserId: "mkt3",
    creationDate: "2025-07-20T08:00:00Z",
    selectedMktUser: null,
  },
  {
    id: "item-5",
    type: "Referral",
    status: "Open",
    name: "Ana Lopez",
    referredBy: "Jhonn Emanuel Carabali Filigrana",
    date: "Jul 15 2025",
    count: 1,
    initials: "AL",
    assignedMktUserId: "mkt4",
    creationDate: "2025-07-15T14:00:00Z",
    selectedMktUser: null,
  },
  {
    id: "soulver-sara",
    type: "Soulver",
    status: "Active",
    name: "Sara Puerta Bustamante",
    referredBy: "",
    date: "Jan 15 2024",
    count: 0,
    initials: "SB",
    assignedMktUserId: null,
    creationDate: "2024-01-15T10:00:00Z",
    selectedMktUser: null,
  },
  {
    id: "soulver-andres",
    type: "Soulver",
    status: "Active",
    name: "Andres Felipe Herrera",
    referredBy: "",
    date: "Feb 20 2024",
    count: 0,
    initials: "AH",
    assignedMktUserId: null,
    creationDate: "2024-02-20T11:30:00Z",
    selectedMktUser: null,
  },
  {
    id: "soulver-jhonn",
    type: "Soulver",
    status: "Active",
    name: "Jhonn Emanuel Carabali Filigrana",
    referredBy: "",
    date: "Mar 1 2024",
    count: 0,
    initials: "JC",
    assignedMktUserId: null,
    creationDate: "2024-03-01T09:00:00Z",
    selectedMktUser: null,
  },
];

const COLORS_ARRAY = ["#98b46d", "#00b4b4", "#ff7f50", "#F4D03F"];

const getRandomMktUser = () => {
  const randomIndex = Math.floor(Math.random() * MKT_USERS.length);
  return MKT_USERS[randomIndex].id;
};

const getInitials = (name) => {
  if (!name || typeof name !== "string" || name.trim() === "") {
    return "US";
  }
  const parts = name.trim().split(/\s+/).filter(Boolean);

  if (parts.length >= 3) {
    const firstNameInitial = parts[0][0];
    const firstLastNameInitial = parts[2][0];
    return (firstNameInitial + firstLastNameInitial).toUpperCase();
  }

  if (parts.length === 2) {
    return (parts[0][0] + parts[1][0]).toUpperCase();
  }

  if (parts.length === 1) {
    return parts[0].substring(0, 2).toUpperCase();
  }

  return "US";
};

const organizeUsersIntoColumns = (users) => {
  const columns = {
    "card-1": [],
    "card-2": [],
    "card-3": [],
    "card-4": [],
  };
  users.forEach((user) => {
    if (user.type === "Soulver") return;

    const cardItem = {
      id: user.id,
      content: { ...user, initials: user.initials || getInitials(user.name) },
    };
    switch (user.status) {
      case "Open":
        columns["card-1"].push(cardItem);
        break;
      case "Banned":
        columns["card-2"].push(cardItem);
        break;
      case "Rejected":
        columns["card-3"].push(cardItem);
        break;
      case "In Progress":
        columns["card-4"].push(cardItem);
        break;
      default:
        columns["card-1"].push(cardItem);
        break;
    }
  });
  return columns;
};

function PplComponent() {
  const [isActive, setIsActive] = useState(
    () => localStorage.getItem("activeTab") || "MKT"
  );
  const [usersData, setUsersData] = useState(() => {
    return INITIAL_ALL_USERS.map((user) => {
      const baseUser = { ...user, referredBy: user.referredBy || "" };
      if (baseUser.type === "Referral" && !baseUser.assignedMktUserId) {
        return { ...baseUser, assignedMktUserId: getRandomMktUser() };
      }
      if (baseUser.assignedMktUserId && !baseUser.selectedMktUser) {
        const selectedMktUser = MKT_USERS.find(
          (mkt) => mkt.id === baseUser.assignedMktUserId
        );
        return { ...baseUser, selectedMktUser };
      }
      return baseUser;
    });
  });

  const [showAllMktUsers, setShowAllMktUsers] = useState(false);
  const [selectedMktFilterId, setSelectedMktFilterId] = useState(null);
  const [selectedReferralUser, setSelectedReferralUser] = useState(null);
  const [searchTerm, setSearchTerm] = useState("");
  const [activeFilter, setActiveFilter] = useState("Referral");
  const [showResults, setShowResults] = useState(false);

  const dropdownRef = useRef(null);
  const searchInputRef = useRef(null);

  const mktUsersToShowInHeader = useMemo(
    () => (showAllMktUsers ? MKT_USERS : MKT_USERS.slice(0, 3)),
    [showAllMktUsers]
  );
  const remainingMktUsersCount = MKT_USERS.length - 3;
  const inProgressUsers = useMemo(
    () => usersData.filter((user) => user.status === "In Progress"),
    [usersData]
  );
  const inProgressCount = inProgressUsers.length;

  const filteredUsers = useMemo(() => {
    const lowerCaseSearchTerm = searchTerm.toLocaleLowerCase();
    const isSearchActive = searchTerm.length > 0;

    if (selectedReferralUser) {
      if (selectedReferralUser.type === "Soulver") {
        const soulverName = selectedReferralUser.name.toLocaleLowerCase();
        return usersData.filter(
          (user) =>
            user.name.toLocaleLowerCase() === soulverName ||
            user.referredBy.toLocaleLowerCase() === soulverName
        );
      }
      if (selectedReferralUser.type === "Referral") {
        const referralName = selectedReferralUser.name.toLocaleLowerCase();
        return usersData.filter(
          (user) => user.name.toLocaleLowerCase() === referralName
        );
      }
    }

    if (selectedMktFilterId) {
      return usersData.filter(
        (user) => user.assignedMktUserId === selectedMktFilterId
      );
    }

    if (isSearchActive) {
      const results = usersData.filter(
        (user) =>
          user.name.toLocaleLowerCase().includes(lowerCaseSearchTerm) ||
          (user.referredBy &&
            user.referredBy.toLocaleLowerCase().includes(lowerCaseSearchTerm))
      );
      return results.filter((user) => user.type === activeFilter);
    }

    return usersData.filter((user) => user.type === activeFilter);
  }, [
    searchTerm,
    activeFilter,
    usersData,
    selectedMktFilterId,
    selectedReferralUser,
  ]);

  const organizedColumns = useMemo(
    () => organizeUsersIntoColumns(filteredUsers),
    [filteredUsers]
  );

  useEffect(() => {
    localStorage.setItem("activeTab", isActive);
  }, [isActive]);

  useEffect(() => {
    function handleClickOutside(event) {
      if (
        dropdownRef.current &&
        !dropdownRef.current.contains(event.target) &&
        searchInputRef.current &&
        !searchInputRef.current.contains(event.target)
      ) {
        setShowResults(false);
      }
    }
    if (showResults) {
      document.addEventListener("mousedown", handleClickOutside);
    }
    return () => document.removeEventListener("mousedown", handleClickOutside);
  }, [showResults]);

  const handleToggle = useCallback((buttonName) => {
    setIsActive(buttonName);
    setSelectedMktFilterId(null);
    setSelectedReferralUser(null);
    setSearchTerm("");
  }, []);

  const handleResultClick = useCallback((user) => {
    setSearchTerm(user.name);
    setSelectedReferralUser(user);
    setShowResults(false);
  }, []);

  const handleSearchChange = useCallback((event) => {
    const value = event.target.value;
    setSearchTerm(value);
    setShowResults(true);
    setSelectedReferralUser(null);
  }, []);

  const handleFilterClick = useCallback((filterType) => {
    setActiveFilter(filterType);
  }, []);

  const handleMktProfileClick = useCallback((user) => {
    setSelectedMktFilterId((prevId) => (prevId === user.id ? null : user.id));
    setSelectedReferralUser(null);
    setSearchTerm("");
  }, []);

  const toggleShowAllMktUsers = useCallback(() => {
    setShowAllMktUsers((prev) => !prev);
    setSelectedMktFilterId(null);
    setSelectedReferralUser(null);
    setSearchTerm("");
  }, []);

  const handleUpdateColumns = useCallback((updateFn) => {
    setUsersData((prevUsersData) => {
      const currentOrganizedColumns = organizeUsersIntoColumns(prevUsersData);
      const newColumns = updateFn(currentOrganizedColumns);
      const updatedUsersData = [];
      for (const columnId in newColumns) {
        newColumns[columnId].forEach((cardItem) => {
          let newStatus = "";
          switch (columnId) {
            case "card-1":
              newStatus = "Open";
              break;
            case "card-2":
              newStatus = "Banned";
              break;
            case "card-3":
              newStatus = "Rejected";
              break;
            case "card-4":
              newStatus = "In Progress";
              break;
            default:
              newStatus = "Open";
              break;
          }
          updatedUsersData.push({
            ...cardItem.content,
            id: cardItem.id,
            status: newStatus,
          });
        });
      }
      return updatedUsersData;
    });
  }, []);

  return (
    <>
      <NavComponent />
      <div className="imagen"></div>
      <div className="flex-container">
        <div className="heder">
          <div className="content-inside">
            <div className="swith-button-container">
              <button
                className={`switch-button mkt ${
                  isActive === "MKT" ? "active" : "inactive"
                }`}
                onClick={() => handleToggle("MKT")}
              >
                MKT
              </button>
              <button
                className={`switch-button recr ${
                  isActive === "RECR" ? "active" : "inactive"
                }`}
                onClick={() => handleToggle("RECR")}
              >
                RECR
              </button>
            </div>
            <div>
              <div className="search-input-wrapper">
                <input
                  type="text"
                  placeholder="Search"
                  value={searchTerm}
                  onChange={handleSearchChange}
                  onFocus={() => setShowResults(true)}
                  ref={searchInputRef}
                />
                <img className="lupa" src={lupa} alt="Search Icon" />
              </div>
              {showResults && (
                <div className="results-dropdown" ref={dropdownRef}>
                  <div className="filter-tabs">
                    <button
                      className={`filter-tab ${
                        activeFilter === "Referral" ? "active" : ""
                      }`}
                      onClick={() => handleFilterClick("Referral")}
                    >
                      Referral
                    </button>
                    <button
                      className={`filter-tab ${
                        activeFilter === "Soulver" ? "active" : ""
                      }`}
                      onClick={() => handleFilterClick("Soulver")}
                    >
                      Soulver
                    </button>
                  </div>
                  <ul className="user-list">
                    {filteredUsers.length > 0 ? (
                      filteredUsers.map((user) => (
                        <li
                          key={user.id}
                          className="user-list-item"
                          onClick={() => handleResultClick(user)}
                        >
                          {user.name}
                          {user.referredBy && activeFilter !== "Referral"
                            ? ` - Referred by: ${user.referredBy}`
                            : ""}
                        </li>
                      ))
                    ) : (
                      <li className="no-results">No results found.</li>
                    )}
                  </ul>
                </div>
              )}
            </div>
            {isActive === "MKT" && (
              <div className="profilesMKT">
                {mktUsersToShowInHeader.map((user, index) => {
                  const userColor = COLORS_ARRAY[index % COLORS_ARRAY.length];
                  const isSelected = selectedMktFilterId === user.id;
                  return (
                    <div
                      className="usersMKT"
                      key={user.id}
                      style={{
                        backgroundColor: isSelected ? "#5a67d8" : userColor,
                        border: isSelected ? "2px solid #3d489b" : "none",
                      }}
                    >
                      <h6
                        data-tooltip-id={`tooltip-${user.id}`}
                        data-tooltip-content={user.name}
                        data-tooltip-place="bottom"
                        onClick={() => handleMktProfileClick(user)}
                      >
                        {getInitials(user.name)}
                      </h6>
                      <Tooltip id={`tooltip-${user.id}`} />
                    </div>
                  );
                })}
                {remainingMktUsersCount > 0 && !showAllMktUsers && (
                  <div
                    className="usersMKT more-button"
                    onClick={toggleShowAllMktUsers}
                  >
                    <h6>+{remainingMktUsersCount}</h6>
                  </div>
                )}
                {showAllMktUsers && (
                  <div
                    className="usersMKT less-button"
                    onClick={toggleShowAllMktUsers}
                  >
                    <h6>-</h6>
                  </div>
                )}
              </div>
            )}
          </div>
        </div>
      </div>
      {isActive === "MKT" && (
        <CardsPplComponent
          columns={organizedColumns}
          mktUsers={MKT_USERS}
          isLoadingMktUsers={false}
          mktUsersError={null}
          selectedMktFilterId={selectedMktFilterId}
          handleUpdateColumns={handleUpdateColumns}
        />
      )}
      {isActive === "RECR" && (
        <CardRecr
          inProgressCount={inProgressCount}
          inProgressUsers={inProgressUsers}
          mktUsers={mktUsersToShowInHeader}
          handleUpdateColumns={handleUpdateColumns}
        />
      )}
    </>
  );
}

export default PplComponent;

// CardsPplComponent.js
import React, { useState, useRef, useEffect, useCallback } from "react";
import "./cards.css";

import Swal from "sweetalert2";
import { Tooltip } from "react-tooltip";

// Mantenemos las utilidades fuera para que sean reusables
const COLORS_ARRAY = [
  "#98b46d",
  "#00b4b4",
  "#ff7f50",
  "#F4D03F",
  "#A3D8A3",
  "#F9E79F",
  "#A9CCE3",
  "#D7BDE2",
];

export const getInitials = (name) => {
  if (!name || typeof name !== "string" || name.trim() === "") {
    return "??";
  }
  const parts = name.trim().split(/\s+/).filter(Boolean);

  if (parts.length === 0) {
    return "??";
  }

  let initials = "";

  if (parts.length === 1) {
    initials = parts[0].substring(0, 2).toUpperCase();
  } else if (parts.length >= 2) {
    initials = (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
  }

  if (initials.length === 0) {
    return "??";
  } else if (initials.length === 1 && name.trim().length >= 2) {
    return name.trim().substring(0, 2).toUpperCase();
  } else if (initials.length === 1) {
    return initials + initials;
  }

  return initials.substring(0, 2);
};

export const formatTimeElapsed = (creationDate) => {
  const created = new Date(creationDate);
  if (isNaN(created.getTime())) {
    return "Invalid Date";
  }

  const now = new Date();
  const diffInSeconds = Math.floor((now - created) / 1000);

  const days = Math.floor(diffInSeconds / (60 * 60 * 24));
  return `${days} ${days !== 1 ? "" : "day"}`;
};

// ====================================================================================
// Componente CardsPplComponent
// ====================================================================================

// Este componente ya no realiza el filtrado. Simplemente renderiza las columnas
// que recibe del componente padre.
function CardsPplComponent({
  columns, // Ahora `columns` ya vienen filtradas desde el padre
  handleUpdateColumns,
  mktUsers = [],
  isLoadingMktUsers = false,
  mktUsersError = null,
  // selectedMktFilterId, selectedReferralUser, selectedReferredBy
  // Estas props ya no son necesarias aquí porque el filtro se hace en el padre.
  // Las mantengo comentadas para que veas que se pueden eliminar.
}) {
  const [openMktSelectorItemId, setOpenMktSelectorItemId] = useState(null);
  const selectorRefs = useRef({});
  const documentClickListenerRef = useRef(null);
  const [, setUpdater] = useState(0);

  // Efecto para el temporizador de "días transcurridos"
  useEffect(() => {
    const intervalId = setInterval(() => {
      setUpdater((prev) => prev + 1);
    }, 1000);

    return () => clearInterval(intervalId);
  }, []);

  // Efecto para cerrar el selector de MKT al hacer clic fuera
  useEffect(() => {
    // Si ya existe un listener, lo eliminamos antes de añadir uno nuevo
    if (documentClickListenerRef.current) {
      document.removeEventListener(
        "mousedown",
        documentClickListenerRef.current
      );
    }

    const handleClickOutside = (event) => {
      if (openMktSelectorItemId) {
        const selectorElement = selectorRefs.current[openMktSelectorItemId];
        if (selectorElement && !selectorElement.contains(event.target)) {
          setOpenMktSelectorItemId(null);
        }
      }
    };

    documentClickListenerRef.current = handleClickOutside;
    document.addEventListener("mousedown", documentClickListenerRef.current);

    return () => {
      if (documentClickListenerRef.current) {
        document.removeEventListener(
          "mousedown",
          documentClickListenerRef.current
        );
      }
    };
  }, [openMktSelectorItemId]);

  const handleMktInitialsClick = useCallback(
    (itemId) => {
      setOpenMktSelectorItemId(
        openMktSelectorItemId === itemId ? null : itemId
      );
    },
    [openMktSelectorItemId]
  );

  const handleMktUserSelect = useCallback(
    (columnId, itemId, selectedUser) => {
      // Esta función llama a `handleUpdateColumns` del padre para actualizar
      // el estado global de `usersData`.
      handleUpdateColumns((prevColumns) => {
        const newColumns = { ...prevColumns };
        const columnIndex = newColumns[columnId].findIndex(
          (item) => item.id === itemId
        );

        if (columnIndex !== -1) {
          const updatedItem = {
            ...newColumns[columnId][columnIndex],
            content: {
              ...newColumns[columnId][columnIndex].content,
              selectedMktUser: selectedUser,
              assignedMktUserId: selectedUser.id,
            },
          };
          newColumns[columnId] = [
            ...newColumns[columnId].slice(0, columnIndex),
            updatedItem,
            ...newColumns[columnId].slice(columnIndex + 1),
          ];
        }
        return newColumns;
      });
      setOpenMktSelectorItemId(null);
    },
    [handleUpdateColumns]
  );

  const [draggingItemData, setDraggingItemData] = useState(null);
  const [dragOverTarget, setDragOverTarget] = useState({
    columnId: null,
    itemId: null,
    position: null,
  });

  const handleDragStart = useCallback((e, itemId, sourceColumnId) => {
    if (sourceColumnId === "card-2") {
      e.preventDefault();
      Swal.fire({
        title: "Movement Denied",
        text: 'This reference is marked as "Banned" and cannot be edited.',
        icon: "info",
        confirmButtonColor: "rgb(48, 192, 209)",
        confirmButtonText: "Ok",
      });
      return;
    }

    if (sourceColumnId === "card-4") {
      e.preventDefault();
      Swal.fire({
        title: "Movement Denied",
        text: 'Items in the "In Progress" column cannot be moved once set.',
        icon: "info",
        confirmButtonColor: "rgb(48, 192, 209)",
        confirmButtonText: "Ok",
      });
      return;
    }
    setDraggingItemData({ itemId, sourceColumnId });
    e.dataTransfer.setData(
      "application/json",
      JSON.stringify({ itemId, sourceColumnId })
    );
    e.dataTransfer.effectAllowed = "move";
    e.currentTarget.classList.add("is-dragging");
  }, []);

  const handleDragEnd = useCallback((e) => {
    setDraggingItemData(null);
    setDragOverTarget({ columnId: null, itemId: null, position: null });
    if (e.currentTarget) {
      e.currentTarget.classList.remove("is-dragging");
    }
  }, []);

  const handleColumnDragOver = useCallback(
    (e, columnId) => {
      e.preventDefault();
      e.dataTransfer.dropEffect = "move";

      if (
        draggingItemData &&
        (draggingItemData.sourceColumnId === "card-2" ||
          draggingItemData.sourceColumnId === "card-4")
      ) {
        e.dataTransfer.dropEffect = "none";
        setDragOverTarget({ columnId: null, itemId: null, position: null });
        return;
      }

      const isOverColumnOrPlaceholder =
        e.target.classList.contains("card") ||
        e.target.classList.contains("no-items");

      if (isOverColumnOrPlaceholder) {
        setDragOverTarget({
          columnId: columnId,
          itemId: null,
          position: "bottom",
        });
      } else {
        setDragOverTarget({ columnId: null, itemId: null, position: null });
      }
    },
    [draggingItemData]
  );

  const handleColumnDragLeave = useCallback((e) => {
    if (!e.currentTarget.contains(e.relatedTarget)) {
      setDragOverTarget({ columnId: null, itemId: null, position: null });
    }
  }, []);

  const handleItemDragOver = useCallback(
    (e, targetItemId, targetColumnId) => {
      e.preventDefault();
      e.stopPropagation();
      e.dataTransfer.dropEffect = "move";

      if (
        draggingItemData &&
        (draggingItemData.sourceColumnId === "card-2" ||
          draggingItemData.sourceColumnId === "card-4")
      ) {
        e.dataTransfer.dropEffect = "none";
        setDragOverTarget({ columnId: null, itemId: null, position: null });
        return;
      }

      if (draggingItemData && draggingItemData.itemId === targetItemId) {
        setDragOverTarget({ columnId: null, itemId: null, position: null });
        return;
      }

      const rect = e.currentTarget.getBoundingClientRect();
      const y = e.clientY - rect.top;
      const isNearTop = y < rect.height / 2;

      setDragOverTarget({
        columnId: targetColumnId,
        itemId: targetItemId,
        position: isNearTop ? "top" : "bottom",
      });
    },
    [draggingItemData]
  );

  const handleDrop = useCallback(
    async (e, targetColumnId, targetItemId = null, dropPosition = null) => {
      e.preventDefault();
      e.stopPropagation();

      const data = JSON.parse(e.dataTransfer.getData("application/json"));
      const { itemId: draggedItemId, sourceColumnId } = data;

      setDragOverTarget({ columnId: null, itemId: null, position: null });

      if (!draggedItemId) return;

      if (sourceColumnId === "card-2" || sourceColumnId === "card-4") {
        return;
      }

      if (targetColumnId === "card-2" && sourceColumnId !== "card-2") {
        const result = await Swal.fire({
          title: "Alert",
          text: "Are you sure you want to mark this reference as 'Banned'? This action is permanent and cannot be undone.",
          icon: "warning",
          showCancelButton: true,
          confirmButtonColor: "rgb(220, 112, 56)",
          cancelButtonColor: "rgb(48, 192, 209)",
          confirmButtonText: "Continue",
          cancelButtonText: "Cancel",
          reverseButtons: true,
        });
        if (!result.isConfirmed) {
          return;
        }
      }
      if (targetColumnId === "card-4" && sourceColumnId !== "card-2") {
        const result = await Swal.fire({
          title: "Alert",
          text: "Are you sure you want to move this reference to 'In Progress'? This action cannot be undone and you will no longer be able to modify the status. The reference will be forwarded to the recruiting team.",
          icon: "warning",
          showCancelButton: true,
          confirmButtonColor: "rgb(220, 112, 56)",
          cancelButtonColor: "rgb(48, 192, 209)",
          confirmButtonText: "Continue",
          cancelButtonText: "Cancel",
          reverseButtons: true,
        });
        if (!result.isConfirmed) {
          return;
        }
      }

      // Llama a la función `handleUpdateColumns` pasada por props para actualizar
      // el estado en el componente padre.
      handleUpdateColumns((prevColumns) => {
        const newColumns = { ...prevColumns };
        const sourceItems = Array.from(newColumns[sourceColumnId] || []);
        const draggedItemIndex = sourceItems.findIndex(
          (item) => item.id === draggedItemId
        );

        if (draggedItemIndex === -1) {
          return prevColumns;
        }

        const [movedItem] = sourceItems.splice(draggedItemIndex, 1);

        let targetItems;
        if (sourceColumnId === targetColumnId) {
          targetItems = sourceItems;
        } else {
          targetItems = Array.from(newColumns[targetColumnId] || []);
        }

        let insertIndex;
        if (targetItemId) {
          const overIndex = targetItems.findIndex(
            (item) => item.id === targetItemId
          );
          if (overIndex === -1) {
            insertIndex = targetItems.length;
          } else {
            if (
              sourceColumnId === targetColumnId &&
              draggedItemIndex < overIndex
            ) {
              insertIndex = overIndex;
            } else {
              insertIndex = dropPosition === "top" ? overIndex : overIndex + 1;
            }
          }
        } else {
          insertIndex = targetItems.length;
        }

        targetItems.splice(insertIndex, 0, movedItem);

        newColumns[sourceColumnId] = sourceItems;
        newColumns[targetColumnId] = targetItems;

        if (sourceColumnId === targetColumnId) {
          const oldOrderIds = prevColumns[sourceColumnId].map(
            (item) => item.id
          );
          const newOrderIds = newColumns[targetColumnId].map((item) => item.id);

          if (JSON.stringify(oldOrderIds) === JSON.stringify(newOrderIds)) {
            return prevColumns;
          }
        }
        return newColumns;
      });
    },
    [handleUpdateColumns]
  );

  const handleCardClick = useCallback(async (itemId, sourceColumnId) => {
    if (sourceColumnId === "card-2") {
      Swal.fire({
        title: "Movement Denied",
        text: 'This reference is marked as "Banned" and cannot be edited.',
        icon: "info",
        confirmButtonColor: "rgb(48, 192, 209)",
        confirmButtonText: "Ok",
      });
      return;
    }
    if (sourceColumnId === "card-4") {
      Swal.fire({
        title: "Movement Denied",
        text: 'Items in the "In Progress" column cannot be moved once set.',
        icon: "info",
        confirmButtonColor: "rgb(48, 192, 209)",
        confirmButtonText: "Ok",
      });
      return;
    }
  }, []);

  const renderColumn = useCallback(
    (columnId, title) => {
      // FIX: Ahora usamos directamente la prop `columns` que ya viene filtrada del padre
      const items = columns[columnId] || [];

      return (
        <div
          id={columnId}
          className={`card ${columnId} ${
            dragOverTarget.columnId === columnId && !dragOverTarget.itemId
              ? "is-drag-over"
              : ""
          }`}
          onDragOver={(e) => handleColumnDragOver(e, columnId)}
          onDrop={(e) => {
            e.preventDefault();
            if (
              draggingItemData &&
              draggingItemData.sourceColumnId !== "card-2" &&
              draggingItemData.sourceColumnId !== "card-4"
            ) {
              if (
                dragOverTarget.columnId === columnId &&
                dragOverTarget.itemId === null
              ) {
                handleDrop(e, columnId);
              } else if (!dragOverTarget.columnId) {
                handleDrop(e, columnId);
              }
            } else if (!draggingItemData) {
              handleDrop(e, columnId);
            }
          }}
          onDragLeave={handleColumnDragLeave}
        >
          <p className="pcard">{title}</p>
          {isLoadingMktUsers && columnId === "card-1" && (
            <div className="loading-message">Loading MKT users...</div>
          )}
          {mktUsersError && columnId === "card-1" && (
            <div className="error-message">{mktUsersError}</div>
          )}

          {Array.isArray(items) && items.length === 0 ? (
            <div
              className="no-items"
              onDragOver={(e) => handleColumnDragOver(e, columnId)}
              onDrop={(e) => {
                e.stopPropagation();
                if (
                  draggingItemData &&
                  draggingItemData.sourceColumnId !== "card-2" &&
                  draggingItemData.sourceColumnId !== "card-4"
                ) {
                  handleDrop(e, columnId);
                } else if (!draggingItemData) {
                  handleDrop(e, columnId);
                }
              }}
            >
              
              {columns[columnId] && columns[columnId].length === 0 && (
                <p className="no-results-message"></p>
              )}
            </div>
          ) : (
            Array.isArray(items) &&
            items.map((item) => (
              <div
                key={item.id}
                id={item.id}
                className={`movable-item
                ${draggingItemData?.itemId === item.id ? "is-dragging" : ""}
                ${
                  dragOverTarget.itemId === item.id &&
                  dragOverTarget.position === "top"
                    ? "is-drag-over-top"
                    : ""
                }
                ${
                  dragOverTarget.itemId === item.id &&
                  dragOverTarget.position === "bottom"
                    ? "is-drag-over-bottom"
                    : ""
                }
              `}
                draggable={columnId !== "card-2" && columnId !== "card-4"}
                onDragStart={(e) => handleDragStart(e, item.id, columnId)}
                onDragEnd={handleDragEnd}
                onDragOver={(e) => handleItemDragOver(e, item.id, columnId)}
                onDrop={(e) => {
                  e.stopPropagation();
                  if (
                    draggingItemData &&
                    draggingItemData.sourceColumnId !== "card-2" &&
                    draggingItemData.sourceColumnId !== "card-4"
                  ) {
                    handleDrop(e, columnId, item.id, dragOverTarget.position);
                  } else if (!draggingItemData) {
                    handleDrop(e, columnId, item.id, dragOverTarget.position);
                  }
                }}
                onClick={() => handleCardClick(item.id, columnId)}
              >
                {typeof item.content === "object" &&
                item.content !== null &&
                (item.content.type === "Referral" ||
                  item.content.type === "Soulver") ? (
                  <div className="custom-card-content">
                    <div className="card-heade">
                      <span className="card-name">{item.content.name}</span>
                    </div>
                    <div
                      style={{
                        display: "flex",
                        flexDirection: "column",
                        position: "relative",
                      }}
                      className="card-referred-by"
                    >
                      <span className="label">
                        {item.content.type === "Referral"
                          ? "Referred by:"
                          : "Type:"}{" "}
                      </span>
                      <span className="value">
                        {item.content.type === "Referral"
                          ? item.content.referredBy
                          : item.content.type}
                      </span>
                    </div>
                    <div className="card-foote">
                      <span className="card-dat">{item.content.date}</span>
                    </div>
                    {item.content.creationDate && (
                      <div className="card-met">
                        {formatTimeElapsed(item.content.creationDate)}
                      </div>
                    )}

                    <div
                      className="card-initials-selector-container"
                      style={{
                        position: "absolute",
                        bottom: "10px",
                        right: "10px",
                      }}
                    >
                      <div
                        className="card-initials-display"
                        onClick={() => handleMktInitialsClick(item.id)}
                        style={{
                          backgroundColor: item.content.selectedMktUser
                            ? COLORS_ARRAY[
                                mktUsers.findIndex(
                                  (user) =>
                                    user.id === item.content.selectedMktUser.id
                                ) % COLORS_ARRAY.length
                              ]
                            : item.content.assignedMktUserId
                            ? COLORS_ARRAY[
                                mktUsers.findIndex(
                                  (user) =>
                                    user.id === item.content.assignedMktUserId
                                ) % COLORS_ARRAY.length
                              ]
                            : "#999",
                          cursor: "pointer",
                        }}
                        data-tooltip-id={`mkt-tooltip-${item.id}`}
                        data-tooltip-content={
                          item.content.selectedMktUser
                            ? item.content.selectedMktUser.name
                            : item.content.assignedMktUserId
                            ? mktUsers.find(
                                (user) =>
                                  user.id === item.content.assignedMktUserId
                              )?.name || "Unassigned MKT User"
                            : "Select MKT User"
                        }
                        data-tooltip-place="bottom"
                      >
                        <h6>
                          {item.content.selectedMktUser
                            ? getInitials(item.content.selectedMktUser.name)
                            : item.content.assignedMktUserId
                            ? getInitials(
                                mktUsers.find(
                                  (user) =>
                                    user.id === item.content.assignedMktUserId
                                )?.name
                              )
                            : "??"}
                        </h6>
                      </div>
                      <Tooltip id={`mkt-tooltip-${item.id}`} />

                      {openMktSelectorItemId === item.id && (
                        <div
                          className="mkt-users-dropdown"
                          ref={(el) => (selectorRefs.current[item.id] = el)}
                        >
                          {isLoadingMktUsers && (
                            <div
                              style={{ padding: "10px", textAlign: "center" }}
                            >
                              Loading users...
                            </div>
                          )}
                          {mktUsersError && !isLoadingMktUsers && (
                            <div
                              style={{
                                padding: "10px",
                                textAlign: "center",
                                color: "red",
                              }}
                            >
                              {mktUsersError}
                            </div>
                          )}
                          {!isLoadingMktUsers &&
                            !mktUsersError &&
                            mktUsers.length > 0 && (
                              <ul>
                                {mktUsers.map((user, idx) => (
                                  <li
                                    key={user.id}
                                    onClick={(e) => {
                                      e.stopPropagation();
                                      handleMktUserSelect(
                                        columnId,
                                        item.id,
                                        user
                                      );
                                    }}
                                    className={
                                      item.content.selectedMktUser &&
                                      item.content.selectedMktUser.id ===
                                        user.id
                                        ? "selected"
                                        : ""
                                    }
                                  >
                                    <div
                                      className="mkt-user-option-initials"
                                      style={{
                                        backgroundColor:
                                          COLORS_ARRAY[
                                            idx % COLORS_ARRAY.length
                                          ],
                                      }}
                                    >
                                      {getInitials(user.name)}
                                    </div>
                                    <span className="mkt-user-option-name">
                                      {user.name}
                                    </span>
                                  </li>
                                ))}
                              </ul>
                            )}
                          {!isLoadingMktUsers &&
                            !mktUsersError &&
                            mktUsers.length === 0 && (
                              <div
                                style={{ padding: "10px", textAlign: "center" }}
                              >
                                No MKT users available.
                              </div>
                            )}
                        </div>
                      )}
                    </div>
                  </div>
                ) : (
                  item.content
                )}
              </div>
            ))
          )}
        </div>
      );
    },
    [
      columns,
      dragOverTarget,
      draggingItemData,
      handleDrop,
      handleDragStart,
      handleDragEnd,
      handleColumnDragOver,
      handleColumnDragLeave,
      handleItemDragOver,
      handleCardClick,
      isLoadingMktUsers,
      mktUsersError,
      mktUsers,
      openMktSelectorItemId,
      handleMktInitialsClick,
      handleMktUserSelect,
    ]
  );

  return (
    <div className="flex-cotent">
      {renderColumn("card-1", "Open")}
      {renderColumn("card-2", "Banned")}
      {renderColumn("card-3", "Rejected")}
      {renderColumn("card-4", "In Progress")}
    </div>
  );
}

export default CardsPplComponent;

codigo css:
    position: relative;


